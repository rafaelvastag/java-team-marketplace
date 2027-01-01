# Código de referência

Troque `com.empresa.contexto` pelo pacote raiz do projeto. **Reaproveite o que já existir**, principalmente o que a biblioteca corporativa oferece: se ela atender, troque o miolo de `Telemetria` pelas chamadas dela e mantenha as garantias.

O código abaixo usa só a API do OpenTelemetry (`io.opentelemetry:opentelemetry-api`). Quem exporta é o agente ou a biblioteca.

## Ponto único de telemetria

```java
package com.empresa.contexto.adapter.observability;

import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.api.common.AttributesBuilder;
import io.opentelemetry.api.metrics.DoubleHistogram;
import io.opentelemetry.api.metrics.LongCounter;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.StatusCode;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.concurrent.atomic.AtomicLong;
import java.util.function.Consumer;
import java.util.function.Function;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/** Único lugar que emite telemetria de negócio. Uma falha aqui nunca chega ao fluxo. */
public final class Telemetria {

    private static final Logger log = LoggerFactory.getLogger(Telemetria.class);
    private static final AtomicLong falhas = new AtomicLong();

    private final Function<Throwable, Enum<?>> classificador;
    private final DoubleHistogram consumo;
    private final LongCounter publicadas;
    private final LongCounter transicoes;

    /** {@code classificador} traduz a exceção em uma categoria fechada, como TIMEOUT ou VALIDACAO. */
    public Telemetria(OpenTelemetry openTelemetry, Function<Throwable, Enum<?>> classificador) {
        this.classificador = classificador;
        Instrumentos i;
        try {
            i = new Instrumentos(openTelemetry);
        } catch (RuntimeException | LinkageError e) {
            avisar(e); // a aplicação sobe do mesmo jeito, só que sem métricas
            i = new Instrumentos(OpenTelemetry.noop());
        }
        this.consumo = i.consumo;
        this.publicadas = i.publicadas;
        this.transicoes = i.transicoes;
    }

    /** O negócio roda exatamente uma vez, e a exceção dele sobe intacta. */
    public void consumir(String fila, Enum<?> fluxo, Consumer<Observacao> negocio) {
        var observacao = new Observacao();
        long inicio = System.nanoTime();
        Throwable falha = null;
        try {
            negocio.accept(observacao);
        } catch (RuntimeException | Error e) {
            falha = e;
            throw e; // o broker precisa saber da falha
        } finally {
            var erro = falha;
            double segundos = (System.nanoTime() - inicio) / 1e9;
            registrar(() -> concluirConsumo(fila, fluxo, observacao, erro, segundos));
        }
    }

    /** {@code envio} só pode retornar depois de o broker confirmar. */
    public void publicar(String fila, Enum<?> fluxo, Runnable envio) {
        boolean confirmado = false;
        try {
            envio.run();
            confirmado = true;
        } finally {
            var resultado = confirmado ? "sucesso" : "falha";
            registrar(() -> publicadas.add(1, atributos(Map.of(
                    "fila", fila, "fluxo", valor(fluxo, "desconhecido"), "resultado", resultado))));
        }
    }

    public void transicao(Map<String, String> atributos) {
        registrar(() -> {
            transicoes.add(1, atributos(atributos));
            var span = Span.current();
            span.setAttribute("negocio.estado.de", atributos.get("de"));
            span.setAttribute("negocio.estado.para", atributos.get("para"));
        });
    }

    /** Tudo o que é telemetria roda aqui dentro, inclusive a leitura dos campos. */
    public void registrar(Runnable telemetria) {
        try {
            telemetria.run();
        } catch (RuntimeException | LinkageError e) {
            avisar(e);
        }
    }

    public static String valor(Enum<?> valor, String padrao) {
        return valor == null ? padrao : valor.name().toLowerCase(Locale.ROOT);
    }

    private void concluirConsumo(String fila, Enum<?> fluxo, Observacao o, Throwable falha, double segundos) {
        var resultado = falha == null ? o.resultado() : Observacao.Resultado.FALHA;
        var erro = falha == null ? valor(o.erro(), "nenhum") : valor(classificador.apply(falha), "desconhecido");
        var atributos = Map.of(
                "fila", fila,
                "fluxo", valor(fluxo, "desconhecido"),
                "arranjo", valor(o.arranjo(), "desconhecido"),
                "resultado", valor(resultado, "desconhecido"),
                "erro", erro);

        // Cada etapa protegida à parte: se a métrica falhar, o span e o log ainda saem.
        registrar(() -> consumo.record(segundos, atributos(atributos)));
        registrar(() -> enriquecerSpan(atributos, o, resultado, erro));
        registrar(() -> logar(atributos, o, resultado, falha, segundos));
    }

    private static void enriquecerSpan(Map<String, String> atributos, Observacao o,
                                       Observacao.Resultado resultado, String erro) {
        var span = Span.current(); // o span de consumo que a instrumentação automática abriu
        atributos.forEach((chave, valor) -> span.setAttribute("negocio." + chave, valor));
        o.ids().forEach((chave, valor) -> span.setAttribute("negocio." + chave, valor));
        if (resultado.erro()) {
            span.setStatus(StatusCode.ERROR, erro); // a categoria, nunca a mensagem da exceção
        }
    }

    private static void logar(Map<String, String> atributos, Observacao o,
                              Observacao.Resultado resultado, Throwable falha, double segundos) {
        var evento = resultado.erro() ? log.atWarn() : log.atInfo();
        for (var a : atributos.entrySet()) evento = evento.addKeyValue(a.getKey(), a.getValue());
        for (var id : o.ids().entrySet()) evento = evento.addKeyValue(id.getKey(), id.getValue());
        if (falha != null) evento = evento.addKeyValue("excecao", falha.getClass().getName());
        evento.addKeyValue("evento", "mensagem_processada")
                .addKeyValue("duracao_ms", Math.round(segundos * 1000))
                .log("Mensagem processada");
    }

    private static Attributes atributos(Map<String, String> valores) {
        AttributesBuilder b = Attributes.builder();
        valores.forEach(b::put);
        return b.build();
    }

    /** Loga a 1ª falha e depois uma a cada 1000, para a telemetria quebrada não virar enxurrada de log. */
    private static void avisar(Throwable e) {
        try {
            long n = falhas.getAndIncrement();
            if (n % 1000 == 0) log.warn("Falha de telemetria ignorada (total: {})", n + 1, e);
        } catch (RuntimeException | LinkageError ignorada) {
            // nem o log da falha pode atrapalhar o fluxo
        }
    }

    private static final class Instrumentos {
        final DoubleHistogram consumo;
        final LongCounter publicadas;
        final LongCounter transicoes;

        Instrumentos(OpenTelemetry openTelemetry) {
            var meter = openTelemetry.getMeter("com.empresa.contexto");
            consumo = meter.histogramBuilder("mensageria.processamento.duracao").setUnit("s")
                    .setExplicitBucketBoundariesAdvice(List.of(0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0, 30.0))
                    .build();
            publicadas = meter.counterBuilder("mensageria.mensagens.publicadas").build();
            transicoes = meter.counterBuilder("negocio.estado.transicoes").build();
        }
    }
}
```

## O que o fluxo informa

```java
package com.empresa.contexto.adapter.observability;

import java.util.LinkedHashMap;
import java.util.Map;

/** O que só se sabe durante o processamento. Nenhum método daqui lança exceção. */
public final class Observacao {

    public enum Resultado {
        SUCESSO(false), DESCARTADA(false), REENVIADA(false), DLQ(true), FALHA(true);

        private final boolean erro;

        Resultado(boolean erro) {
            this.erro = erro;
        }

        boolean erro() {
            return erro;
        }
    }

    private Enum<?> arranjo;
    private Enum<?> erro;
    private Resultado resultado = Resultado.SUCESSO;
    private final Map<String, String> ids = new LinkedHashMap<>();

    public void arranjo(Enum<?> arranjo) {
        this.arranjo = arranjo;
    }

    /** ID técnico, para achar o evento depois. Vai para o span e o log, nunca para a métrica. */
    public void id(String nome, Object valor) {
        if (nome != null && valor != null) ids.put(nome, String.valueOf(valor));
    }

    /** Use quando o próprio consumidor decide o destino, sem lançar exceção. {@code erro} pode ser nulo. */
    public void concluir(Resultado resultado, Enum<?> erro) {
        this.resultado = resultado == null ? Resultado.SUCESSO : resultado;
        this.erro = erro;
    }

    Enum<?> arranjo() {
        return arranjo;
    }

    Enum<?> erro() {
        return erro;
    }

    Resultado resultado() {
        return resultado;
    }

    Map<String, String> ids() {
        return ids;
    }
}
```

### Uso no consumidor

Esqueleto. A anotação, o DTO, o mapper e o caso de uso são os do seu projeto.

```java
void consumir(MensagemDto dto) {
    telemetria.consumir("liquidacao-entrada", Fluxo.LIQUIDACAO, observacao -> {
        var comando = mapper.paraComando(dto);          // dentro: mensagem malformada conta como falha
        observacao.arranjo(comando.arranjo());
        observacao.id("evento_id", comando.eventoId());
        switch (casoDeUso.executar(comando)) {
            case JA_PROCESSADA -> observacao.concluir(DESCARTADA, null);
            case REGISTRO_TRAVADO -> observacao.concluir(REENVIADA, Erro.LOCK);
            case PROCESSADA -> { }
        }
    });
}
```

**Passe valores prontos.** Em `observacao.arranjo(comando.pagamento().arranjo())`, um `pagamento()` nulo lança exceção **antes** de a telemetria começar, e isso derruba o fluxo. Quando for preciso navegar por campos que podem ser nulos, proteja a leitura:

```java
telemetria.registrar(() -> observacao.arranjo(comando.pagamento().arranjo()));
```

Se o consumidor confirma a mensagem na mão (`complete`, `ack`), confirme dentro do bloco.

## Porta de transição

```java
package com.empresa.contexto.application.port.out;

/** Java puro: a aplicação não conhece a telemetria. A implementação nunca lança exceção. */
public interface RegistrarTransicaoPort {

    void registrar(Transicao transicao);

    enum Resultado { SUCESSO, REJEITADA, NAO_MAPEADA, ERRO }

    /** Qualquer campo pode ser nulo. */
    record Transicao(Enum<?> de, Enum<?> para, Enum<?> evento, Resultado resultado, Enum<?> motivo) {
    }
}
```

```java
package com.empresa.contexto.adapter.out.observability;

import com.empresa.contexto.adapter.observability.Telemetria;
import com.empresa.contexto.application.port.out.RegistrarTransicaoPort;
import java.util.Map;

public final class TransicaoAdapter implements RegistrarTransicaoPort {

    private final Telemetria telemetria;
    private final String maquina;

    public TransicaoAdapter(Telemetria telemetria, String maquina) {
        this.telemetria = telemetria;
        this.maquina = maquina;
    }

    @Override
    public void registrar(Transicao t) {
        telemetria.registrar(() -> telemetria.transicao(Map.of(
                "maquina", maquina,
                "de", Telemetria.valor(t.de(), "desconhecido"),
                "para", Telemetria.valor(t.para(), "desconhecido"),
                "evento", Telemetria.valor(t.evento(), "desconhecido"),
                "resultado", Telemetria.valor(t.resultado(), "desconhecido"),
                "motivo", Telemetria.valor(t.motivo(), "nenhum"))));
    }
}
```

Registre o sucesso **depois do commit**. Com transação, isso fica na borda que a controla, não no meio do serviço. Conflito de versão ao salvar é `ERRO`, com motivo próprio.

## Montagem

```java
@Bean
Telemetria telemetria(@Value("${telemetria.habilitada:true}") boolean habilitada) {
    var otel = habilitada ? GlobalOpenTelemetry.get() : OpenTelemetry.noop();
    return new Telemetria(otel, ClassificadorDeErros::classificar);
}
```

`GlobalOpenTelemetry.get()` serve quando há agente Java. Com starter ou biblioteca que publica um bean `OpenTelemetry`, injete o bean. A propriedade desliga métricas de negócio sem novo código.

## Testes obrigatórios

```java
package com.empresa.contexto;

import static com.empresa.contexto.adapter.observability.Observacao.Resultado.DESCARTADA;
import static com.empresa.contexto.adapter.observability.Observacao.Resultado.DLQ;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatCode;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.anyList;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.RETURNS_DEEP_STUBS;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

import com.empresa.contexto.adapter.observability.Telemetria;
import com.empresa.contexto.adapter.out.observability.TransicaoAdapter;
import com.empresa.contexto.application.port.out.RegistrarTransicaoPort.Resultado;
import com.empresa.contexto.application.port.out.RegistrarTransicaoPort.Transicao;
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.common.AttributeKey;
import io.opentelemetry.api.metrics.DoubleHistogram;
import io.opentelemetry.api.metrics.LongCounter;
import io.opentelemetry.api.metrics.Meter;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.sdk.metrics.data.MetricData;
import io.opentelemetry.sdk.testing.junit5.OpenTelemetryExtension;
import java.util.concurrent.atomic.AtomicInteger;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;

class ObservabilidadeTest {

    enum Fluxo { LIQUIDACAO }
    enum Arranjo { ARRANJO_A }
    enum Estado { PENDENTE, LIQUIDADO }
    enum Erro { VALIDACAO, TECNICO }

    @RegisterExtension
    static final OpenTelemetryExtension otel = OpenTelemetryExtension.create();

    private Telemetria telemetria;

    @BeforeEach // a extensão descarta os instrumentos criados antes de cada teste
    void preparar() {
        telemetria = new Telemetria(otel.getOpenTelemetry(), e -> Erro.TECNICO);
    }

    // ---- regra zero: a telemetria nunca derruba o fluxo ----

    /** Instrumentos que falham a cada uso, com um classificador que também falha. */
    private static Telemetria quebrada() {
        var ruim = mock(OpenTelemetry.class, RETURNS_DEEP_STUBS);
        var instrumento = mock(DoubleHistogram.class, i -> {
            throw new IllegalStateException("telemetria quebrada");
        });
        var contador = mock(LongCounter.class, i -> {
            throw new IllegalStateException("telemetria quebrada");
        });
        var medidor = mock(Meter.class, RETURNS_DEEP_STUBS);
        when(ruim.getMeter(anyString())).thenReturn(medidor);
        when(medidor.histogramBuilder(anyString())
                .setUnit(anyString())
                .setExplicitBucketBoundariesAdvice(anyList()).build()).thenReturn(instrumento);
        when(medidor.counterBuilder(anyString()).build()).thenReturn(contador);
        return new Telemetria(ruim, e -> { throw new NullPointerException("classificador quebrado"); });
    }

    @Test
    void telemetriaQuebradaProcessaAMensagemUmaUnicaVez() {
        var vezes = new AtomicInteger();

        assertThatCode(() -> {
            quebrada().consumir("fila", Fluxo.LIQUIDACAO, o -> vezes.incrementAndGet());
            quebrada().publicar("fila", Fluxo.LIQUIDACAO, vezes::incrementAndGet);
            new TransicaoAdapter(quebrada(), "m").registrar(null);
        }).doesNotThrowAnyException();

        assertThat(vezes).hasValue(2);
    }

    @Test
    void telemetriaQuebradaNaoTrocaAExcecaoDoNegocio() {
        var erro = new IllegalArgumentException("negócio");

        assertThatThrownBy(() -> quebrada().consumir("fila", Fluxo.LIQUIDACAO, o -> { throw erro; })).isSameAs(erro);
        assertThatThrownBy(() -> quebrada().publicar("fila", Fluxo.LIQUIDACAO, () -> { throw erro; })).isSameAs(erro);
    }

    @Test
    void semInstrumentosAAplicacaoSobe() {
        var ruim = mock(OpenTelemetry.class, i -> { throw new IllegalStateException("sem SDK"); });

        assertThatCode(() -> new Telemetria(ruim, e -> Erro.TECNICO)).doesNotThrowAnyException();
    }

    @Test
    void camposNulosViramDesconhecido() {
        telemetria.consumir("fila", null, o -> {
            o.arranjo(null);
            o.id("evento_id", null);
        });

        assertThat(atributo("mensageria.processamento.duracao", "arranjo")).isEqualTo("desconhecido");
        assertThat(atributo("mensageria.processamento.duracao", "fluxo")).isEqualTo("desconhecido");
    }

    // ---- cada desfecho ----

    @Test
    void sucessoContaUmaVezEOIdFicaSoNoSpan() {
        noSpan(() -> telemetria.consumir("fila", Fluxo.LIQUIDACAO, o -> {
            o.arranjo(Arranjo.ARRANJO_A);
            o.id("evento_id", "E1");
        }));

        var metrica = metrica("mensageria.processamento.duracao");
        assertThat(metrica.getHistogramData().getPoints()).singleElement().satisfies(p -> {
            assertThat(p.getCount()).isEqualTo(1);
            assertThat(p.getAttributes().asMap().values()).doesNotContain("E1");
        });
        assertThat(atributo("mensageria.processamento.duracao", "resultado")).isEqualTo("sucesso");
        assertThat(otel.getSpans().getFirst().getAttributes().get(AttributeKey.stringKey("negocio.evento_id"))).isEqualTo("E1");
    }

    @Test
    void falhaMarcaOSpanComACategoriaESemAMensagem() {
        noSpan(() -> assertThatThrownBy(() -> telemetria.consumir("fila", Fluxo.LIQUIDACAO, o -> {
            throw new IllegalStateException("documento 123 inválido");
        })).isInstanceOf(IllegalStateException.class));

        assertThat(atributo("mensageria.processamento.duracao", "erro")).isEqualTo("tecnico");
        var span = otel.getSpans().getFirst();
        assertThat(span.getStatus().getStatusCode()).isEqualTo(StatusCode.ERROR);
        assertThat(span.toString()).doesNotContain("documento 123");
    }

    @Test
    void destinoDecididoPeloConsumidorTambemAparece() {
        noSpan(() -> telemetria.consumir("fila", Fluxo.LIQUIDACAO, o -> o.concluir(DLQ, Erro.VALIDACAO)));

        assertThat(atributo("mensageria.processamento.duracao", "resultado")).isEqualTo("dlq");
        assertThat(otel.getSpans().getFirst().getStatus().getStatusCode()).isEqualTo(StatusCode.ERROR);
    }

    @Test
    void duplicadaNaoEhErro() {
        noSpan(() -> telemetria.consumir("fila", Fluxo.LIQUIDACAO, o -> o.concluir(DESCARTADA, null)));

        assertThat(atributo("mensageria.processamento.duracao", "resultado")).isEqualTo("descartada");
        assertThat(otel.getSpans().getFirst().getStatus().getStatusCode()).isEqualTo(StatusCode.UNSET);
    }

    @Test
    void publicacaoETransicao() {
        telemetria.publicar("saida", Fluxo.LIQUIDACAO, () -> { });
        new TransicaoAdapter(telemetria, "pagamento").registrar(
                new Transicao(Estado.PENDENTE, Estado.LIQUIDADO, null, Resultado.SUCESSO, null));

        assertThat(atributo("mensageria.mensagens.publicadas", "resultado")).isEqualTo("sucesso");
        assertThat(atributo("negocio.estado.transicoes", "para")).isEqualTo("liquidado");
    }

    private static void noSpan(Runnable acao) {
        var span = otel.getOpenTelemetry().getTracer("teste").spanBuilder("process").startSpan();
        try (var escopo = span.makeCurrent()) {
            acao.run();
        } finally {
            span.end();
        }
    }

    private static MetricData metrica(String nome) {
        return otel.getMetrics().stream().filter(m -> m.getName().equals(nome)).findFirst().orElseThrow();
    }

    private static String atributo(String metrica, String nome) {
        return metrica(metrica).getData().getPoints().iterator().next().getAttributes().get(AttributeKey.stringKey(nome));
    }
}
```

## Regras de arquitetura

Acrescente ao teste ArchUnit do projeto, ajustando os pacotes da biblioteca corporativa:

```java
@ArchTest
static final ArchRule telemetriaTemUmSoLugar = noClasses()
        .that().resideOutsideOfPackages("..adapter.observability..", "..adapter.out.observability..", "..config..")
        .should().dependOnClassesThat().resideInAnyPackage("io.opentelemetry..");

@ArchTest
static final ArchRule semMicrometerDireto = noClasses()
        .should().dependOnClassesThat().resideInAPackage("io.micrometer..");
```
