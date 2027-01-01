---
name: observabilidade
description: Use ao criar, alterar ou revisar consumidores e publicadores de fila, máquinas de estado, métricas, logs, spans ou traces em aplicações Java/Spring Boot. Define o padrão do time com biblioteca corporativa, OpenTelemetry, Grafana e Dynatrace — telemetria que nunca derruba o fluxo, métricas por fila e por transição, spans pesquisáveis por evento e dashboards.
---

# Observabilidade: padrão do time

Código pronto: `references/codigo.md`. Configuração, consultas e conferência: `references/configuracao.md`.
Valores, nomes e padrões **deste projeto e da empresa**: `docs/observabilidade.md`, no repositório da aplicação.

## Regra zero: a telemetria nunca derruba o fluxo

Inegociável, e vale mais do que qualquer outra regra desta skill. Nenhuma falha de métrica, span ou log de telemetria pode:

- lançar exceção para o negócio, nem trocar ou esconder a exceção dele;
- fazer uma mensagem ser reprocessada, abandonada ou enviada à DLQ;
- causar rollback, ou impedir commit ou confirmação;
- atrasar o processamento esperando rede;
- impedir a aplicação de subir ou ficar pronta.

Na prática:

1. Toda telemetria passa por um ponto único que captura a falha **dela** (`Telemetria.registrar`).
2. **A montagem dos argumentos também.** Em `metrica.registrar(evento.getArranjo().name())`, o erro acontece antes da chamada.
3. Telemetria nunca fica no mesmo `try` do negócio. Registrar o sucesso dentro do `try` faz a falha da métrica virar falha da mensagem.
4. Envio sempre assíncrono, em lote, com fila limitada e descarte.
5. **Todo fluxo tem teste com a telemetria falhando:** a mensagem é processada uma única vez.

## Que ferramenta usar

Nesta ordem, pare na primeira que atender:

1. o que a biblioteca corporativa já gera sozinha;
2. um recurso dela que está desligado;
3. um ponto de extensão dela;
4. a API do OpenTelemetry, com justificativa.

- Sem biblioteca corporativa no projeto, comece no item 4.
- **Não use Micrometer direto no código do time.** Se a biblioteca ou o Spring usam por dentro, tudo bem.
- Não contorne, copie nem altere a biblioteca corporativa.

## O que vai para onde

| Pergunta | Sinal | Onde |
|---|---|---|
| Está tudo bem? Quantas, quão rápido, quantas falharam? | Métrica | Grafana |
| O que aconteceu com **este** evento? | Span e trace | Dynatrace |
| Qual foi o detalhe do erro? | Log, ligado ao trace | Dynatrace |

## Métricas

Se a biblioteca corporativa já gera a informação, **use o nome dela**. Se o projeto tem prefixo ou padrão de nomes em `docs/observabilidade.md`, ele vence. Sem nenhum dos dois:

| Métrica | Tipo | Quando | Atributos |
|---|---|---|---|
| `mensageria.processamento.duracao` | Histograma (s) | a cada entrega consumida | `fila`, `fluxo`, `arranjo`, `resultado`, `erro` |
| `mensageria.mensagens.publicadas` | Contador | depois de o broker confirmar, ou falhar | `fila`, `fluxo`, `resultado` |
| `negocio.estado.transicoes` | Contador | a cada transição tentada | `maquina`, `de`, `para`, `evento`, `resultado`, `motivo` |

- **O histograma já traz a contagem.** Não crie um contador ao lado dele.
- Não crie métrica por fila, fluxo ou resultado: a variação vai nos atributos.
- Fluxo novo **reaproveita** estas métricas com outro valor de `fila` e `fluxo`. Métrica nova só quando responde a uma pergunta que estas não respondem.
- Cada entrega é contada uma vez, em um único ponto.
- Tamanho de fila e de DLQ vem do broker, não da aplicação.

### Atributos

1. Valor de **lista fechada** (enum), registrado em `docs/observabilidade.md`. Se não estiver lá, pergunte.
2. **Proibido em métrica:** ID de qualquer tipo, documento, valor, data, mensagem de erro, URL e texto livre.
3. Nulo ou fora da lista vira `desconhecido`.
4. `erro` é uma categoria do projeto (`timeout`, `validacao`, `lock`), não o nome da exceção.
5. Antes de criar um atributo, multiplique os valores possíveis de todos. Passou de 1.000 combinações por pod, reveja.

### Resultados do consumo

| Valor | Significa | É erro? |
|---|---|---|
| `sucesso` | Processada | Não |
| `descartada` | Tratada sem efeito, como duplicada | Não |
| `reenviada` | Voltou de propósito, como registro travado | Não |
| `dlq` | O consumidor mandou para a dead-letter | Sim |
| `falha` | Exceção, e o broker vai reentregar | Sim |

`falha` é por tentativa: uma mensagem que falha 3 vezes e depois passa conta 3 falhas e 1 sucesso.

Transição: `sucesso` só **depois do commit**; `rejeitada` é a que a máquina não permite; `nao_mapeada` é a combinação de estado e evento que ninguém previu; `erro` é a permitida que falhou por causa técnica.

## Spans

- **Enriqueça o span que a instrumentação automática já abriu** (`Span.current()`). Não crie outro para o mesmo consumo.
- Span próprio só para etapa que mereça tempo separado, como uma chamada externa que ninguém instrumenta.
- No span vão os atributos da métrica e os **IDs** que permitem achar o evento depois: ID do evento e ID da operação, com o **mesmo nome em todos os fluxos**.
- Erro tratado no `catch` também marca o span. Use a categoria; a mensagem da exceção pode trazer dado sensível.
- Ao publicar, o contexto (`traceparent`) vai junto, inclusive em reenvio, republicação e troca de thread.
- Todo span aberto à mão é encerrado em `finally`, e todo `Scope`, em `try-with-resources`.

Um fluxo está coberto quando, no Dynatrace, com o ID do evento ou da operação, dá para ver:

1. que o evento chegou, quando e por qual fila;
2. o tipo, o arranjo e os demais atributos de negócio;
3. o estado anterior e o novo;
4. se deu certo ou errado, e o motivo;
5. se foi reentregue;
6. se foi reenviado de propósito, e por quê;
7. o que foi publicado em seguida;
8. o tempo de cada parte: banco, API, publicação;
9. os outros eventos da mesma operação, mesmo horas depois;
10. os logs daquele processamento.

## Logs

- Estruturados, com pares chave-valor, `trace_id` e `span_id`.
- Uma linha de resultado por mensagem. Stack trace em um único ponto.
- IDs técnicos vão no log e no span. Nunca logar conteúdo da mensagem, dado pessoal, dado de conta, token ou segredo.
- `INFO` resultado normal; `WARN` falha que será reprocessada ou transição rejeitada; `ERROR` exige ação humana.

## Dashboards

Fluxo novo só está pronto quando aparece em um painel com dados reais.

- **Primeiro, inclua o fluxo nos painéis que já existem**, por filtro ou atributo. Painel novo só para pergunta nova.
- Cada gráfico responde a uma pergunta escrita no título.
- Painel de negócio não usa termo técnico.

## Onde fica no código (hexagonal)

| O quê | Onde |
|---|---|
| Ponto único de telemetria | `adapter.observability` |
| Uso no consumidor e no publicador | `adapter.in.messaging` e `adapter.out.messaging` |
| Transições | porta `application.port.out`, implementada em `adapter.out.observability` |
| Montagem | `config` |

`domain` e `application` nunca importam OpenTelemetry, Micrometer, SLF4J nem a biblioteca corporativa.

## Checklist

- [ ] Existe teste com a telemetria falhando, e a mensagem é processada uma única vez?
- [ ] A exceção do negócio chega igual a quem chamou?
- [ ] Todo desfecho tem métrica e span, com teste?
- [ ] A biblioteca corporativa foi considerada primeiro?
- [ ] Nenhuma métrica tem ID ou valor aberto?
- [ ] As 10 perguntas estão respondidas?
- [ ] O contexto do trace chega à mensagem publicada?
- [ ] Nenhum dado sensível em métrica, span ou log?
- [ ] O fluxo aparece no painel?
