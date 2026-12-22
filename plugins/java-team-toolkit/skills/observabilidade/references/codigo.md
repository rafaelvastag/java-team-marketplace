# Código de referência

Troque `com.empresa.contexto` pelo pacote raiz do projeto. Reaproveite se algo equivalente já existir.

## Etiquetas da mensagem

```java
package com.empresa.contexto.adapter.in.messaging;

/** Etiquetas de uma mensagem. Arranjo e contexto só são conhecidos depois de ler o conteúdo. */
public final class ObservacaoMensagem {

    static final String DESCONHECIDO = "desconhecido";

    private String arranjo = DESCONHECIDO;
    private String contexto = DESCONHECIDO;
    private String resultado = "sucesso";

    /** Enum, nunca String: garante um conjunto fechado de valores. */
    public void identificar(Enum<?> arranjo, Enum<?> contexto) {
        this.arranjo = valor(arranjo);
        this.contexto = valor(contexto);
    }

    /** Mensagem tratada sem efeito, como uma duplicada. Não é falha. */
    public void descartar() {
        this.resultado = "descartada";
    }

    String arranjo() {
        return arranjo;
    }

    String contexto() {
        return contexto;
    }

    String resultado() {
        return resultado;
    }

    static String valor(Enum<?> valor) {
        return valor == null ? DESCONHECIDO : valor.name().toLowerCase(java.util.Locale.ROOT);
    }
}
```

## Observador de fila

```java
package com.empresa.contexto.adapter.in.messaging;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Tags;
import io.micrometer.core.instrument.Timer;
import java.time.Duration;
import java.util.function.Consumer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/** Envolve o processamento de cada mensagem. É o único lugar que emite métricas de fila. */
public final class ObservadorDeFila {

    private static final Logger log = LoggerFactory.getLogger(ObservadorDeFila.class);

    private final MeterRegistry registry;

    public ObservadorDeFila(MeterRegistry registry) {
        this.registry = registry;
    }

    public void observar(String fila, Enum<?> fluxo, Consumer<ObservacaoMensagem> processamento) {
        var observacao = new ObservacaoMensagem();
        var inicio = Timer.start(registry);
        try {
            processamento.accept(observacao);
            registrar(inicio, fila, fluxo, observacao, observacao.resultado(), "nenhum");
        } catch (RuntimeException | Error e) {
            registrar(inicio, fila, fluxo, observacao, "falha", e.getClass().getSimpleName());
            throw e; // o broker precisa saber da falha para reentregar ou mandar à dead-letter
        }
    }

    private void registrar(Timer.Sample inicio, String fila, Enum<?> fluxo,
                           ObservacaoMensagem observacao, String resultado, String erro) {
        var tags = Tags.of(
                "fila", fila,
                "fluxo", ObservacaoMensagem.valor(fluxo),
                "arranjo", observacao.arranjo(),
                "contexto", observacao.contexto(),
                "resultado", resultado);

        Counter.builder("mensageria.mensagens.processadas")
                .description("Tentativas de processamento de mensagem")
                .tags(tags.and("erro", erro))
                .register(registry)
                .increment();

        var duracao = inicio.stop(Timer.builder("mensageria.processamento.duracao")
                .description("Tempo de processamento de uma mensagem")
                .serviceLevelObjectives(
                        Duration.ofMillis(50), Duration.ofMillis(100), Duration.ofMillis(250),
                        Duration.ofMillis(500), Duration.ofSeconds(1), Duration.ofSeconds(5),
                        Duration.ofSeconds(30))
                .tags(tags)
                .register(registry));

        var evento = "falha".equals(resultado) ? log.atWarn() : log.atInfo();
        evento.addKeyValue("evento", "mensagem_processada")
                .addKeyValue("fila", fila)
                .addKeyValue("fluxo", ObservacaoMensagem.valor(fluxo))
                .addKeyValue("arranjo", observacao.arranjo())
                .addKeyValue("contexto", observacao.contexto())
                .addKeyValue("resultado", resultado)
                .addKeyValue("erro", erro)
                .addKeyValue("duracao_ms", duracao / 1_000_000)
                .log("Mensagem processada");
    }
}
```

### Uso no consumidor

Esqueleto. A anotação, o DTO, o mapper e o caso de uso são os do seu projeto.

```java
void consumir(MensagemDto dto) {
    observador.observar("liquidacao-entrada", Fluxo.LIQUIDACAO, observacao -> {
        var comando = mapper.paraComando(dto);
        observacao.identificar(comando.arranjo(), comando.contexto());
        if (casoDeUso.executar(comando) == Resultado.JA_PROCESSADA) {
            observacao.descartar();
        }
    });
}
```

A leitura do conteúdo fica **dentro** do observador, para que mensagem malformada conte como falha.
Se o listener recebe o DTO já convertido, a falha de conversão acontece antes: trate no error handler.

Em consumo com confirmação manual, confirme a mensagem dentro do observador. Assim, falha ao confirmar também conta.

## Porta de transição

```java
package com.empresa.contexto.application.port.out;

/** Porta de saída em Java puro: a aplicação não conhece Micrometer nem OpenTelemetry. */
public interface RegistrarTransicaoPort {

    void registrar(TransicaoObservada transicao);

    enum Resultado { SUCESSO, REJEITADA, ERRO }

    /** {@code motivo} é nulo quando a transição deu certo. */
    record TransicaoObservada(
            Enum<?> de, Enum<?> para, Enum<?> evento,
            Enum<?> fluxo, Enum<?> arranjo,
            Resultado resultado, Enum<?> motivo) {
    }
}
```

## Adapter de transição

```java
package com.empresa.contexto.adapter.out.observability;

import com.empresa.contexto.application.port.out.RegistrarTransicaoPort;
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import java.util.Locale;

public final class MicrometerTransicaoAdapter implements RegistrarTransicaoPort {

    private final MeterRegistry registry;
    private final String maquina;

    public MicrometerTransicaoAdapter(MeterRegistry registry, String maquina) {
        this.registry = registry;
        this.maquina = maquina;
    }

    @Override
    public void registrar(TransicaoObservada t) {
        Counter.builder("negocio.estado.transicoes")
                .description("Transições de estado tentadas, com o resultado")
                .tag("maquina", maquina)
                .tag("de", valor(t.de(), "desconhecido"))
                .tag("para", valor(t.para(), "desconhecido"))
                .tag("evento", valor(t.evento(), "desconhecido"))
                .tag("fluxo", valor(t.fluxo(), "desconhecido"))
                .tag("arranjo", valor(t.arranjo(), "desconhecido"))
                .tag("resultado", valor(t.resultado(), "desconhecido"))
                .tag("motivo", valor(t.motivo(), "nenhum"))
                .register(registry)
                .increment();
    }

    private static String valor(Enum<?> valor, String padrao) {
        return valor == null ? padrao : valor.name().toLowerCase(Locale.ROOT);
    }
}
```

### Uso no serviço de aplicação

Esqueleto. O domínio decide se a transição vale; a aplicação só registra o que aconteceu.

```java
var de = registro.estado();
try {
    registro.aplicar(evento);              // o domínio lança TransicaoInvalidaException
    salvarRegistro.salvar(registro);
} catch (TransicaoInvalidaException e) {
    transicoes.registrar(observada(de, e.destino(), REJEITADA, e.motivo()));
    throw e;
} catch (RuntimeException e) {
    transicoes.registrar(observada(de, registro.estado(), ERRO, Motivo.FALHA_TECNICA));
    throw e;
}
transicoes.registrar(observada(de, registro.estado(), SUCESSO, null)); // só depois de persistir
```

Se houver transação, registre o sucesso depois do commit.
Com vários pods, um conflito de versão ao salvar é `ERRO`, com motivo próprio (ex.: `CONFLITO_DE_VERSAO`).

## Testes

```java
package com.empresa.contexto;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import com.empresa.contexto.adapter.in.messaging.ObservadorDeFila;
import com.empresa.contexto.adapter.out.observability.MicrometerTransicaoAdapter;
import com.empresa.contexto.application.port.out.RegistrarTransicaoPort.Resultado;
import com.empresa.contexto.application.port.out.RegistrarTransicaoPort.TransicaoObservada;
import io.micrometer.core.instrument.simple.SimpleMeterRegistry;
import org.junit.jupiter.api.Test;

class ObservabilidadeTest {

    enum Fluxo { LIQUIDACAO }
    enum Arranjo { ARRANJO_A }
    enum Contexto { CONTEXTO_A }
    enum Estado { PENDENTE, LIQUIDADO }
    enum Evento { CONFIRMACAO }
    enum Motivo { TRANSICAO_INVALIDA }

    private final SimpleMeterRegistry registry = new SimpleMeterRegistry();
    private final ObservadorDeFila observador = new ObservadorDeFila(registry);

    @Test
    void contaSucessoComTodasAsTags() {
        observador.observar("fila-teste", Fluxo.LIQUIDACAO,
                o -> o.identificar(Arranjo.ARRANJO_A, Contexto.CONTEXTO_A));

        assertThat(registry.get("mensageria.mensagens.processadas")
                .tags("fila", "fila-teste", "fluxo", "liquidacao", "arranjo", "arranjo_a",
                        "contexto", "contexto_a", "resultado", "sucesso", "erro", "nenhum")
                .counter().count()).isEqualTo(1);
        assertThat(registry.get("mensageria.processamento.duracao")
                .tag("resultado", "sucesso").timer().count()).isEqualTo(1);
    }

    @Test
    void contaFalhaEPropagaAExcecao() {
        assertThatThrownBy(() -> observador.observar("fila-teste", Fluxo.LIQUIDACAO, o -> {
            throw new IllegalStateException("x");
        })).isInstanceOf(IllegalStateException.class);

        assertThat(registry.get("mensageria.mensagens.processadas")
                .tags("resultado", "falha", "erro", "IllegalStateException", "arranjo", "desconhecido")
                .counter().count()).isEqualTo(1);
        assertThat(registry.find("mensageria.mensagens.processadas")
                .tag("resultado", "sucesso").counter()).isNull();
    }

    @Test
    void duplicadaNaoEhFalha() {
        observador.observar("fila-teste", Fluxo.LIQUIDACAO, o -> o.descartar());

        assertThat(registry.get("mensageria.mensagens.processadas")
                .tag("resultado", "descartada").counter().count()).isEqualTo(1);
    }

    @Test
    void contaTransicaoCertaERejeitada() {
        var metricas = new MicrometerTransicaoAdapter(registry, "pagamento");
        metricas.registrar(new TransicaoObservada(Estado.PENDENTE, Estado.LIQUIDADO, Evento.CONFIRMACAO,
                Fluxo.LIQUIDACAO, Arranjo.ARRANJO_A, Resultado.SUCESSO, null));
        metricas.registrar(new TransicaoObservada(Estado.LIQUIDADO, Estado.PENDENTE, Evento.CONFIRMACAO,
                Fluxo.LIQUIDACAO, Arranjo.ARRANJO_A, Resultado.REJEITADA, Motivo.TRANSICAO_INVALIDA));

        assertThat(registry.get("negocio.estado.transicoes")
                .tags("resultado", "sucesso", "motivo", "nenhum").counter().count()).isEqualTo(1);
        assertThat(registry.get("negocio.estado.transicoes")
                .tags("resultado", "rejeitada", "motivo", "transicao_invalida").counter().count()).isEqualTo(1);
    }
}
```

