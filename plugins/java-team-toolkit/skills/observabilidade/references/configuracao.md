# Configuração, consultas e conferência

## 1. Descubra como a aplicação é instrumentada

Procure nas dependências, no Dockerfile, no manifesto do Kubernetes e nas variáveis `OTEL_*`.

| Caminho | Sinal |
|---|---|
| Biblioteca corporativa | artefato interno de observabilidade, no parent, no BOM ou como starter |
| Agente Java do OpenTelemetry | `-javaagent:opentelemetry-javaagent.jar` |
| Starter do Spring | `spring-boot-starter-opentelemetry` |
| Starter da comunidade OpenTelemetry | `opentelemetry-spring-boot-starter` |
| Dynatrace OneAgent | injetado pelo operador ou pela imagem |

A biblioteca pode conviver com um agente. Dois SDKs, ou dois exportadores da mesma métrica, duplicam dados: pare e pergunte. Não troque a instrumentação por conta própria.

**Amostragem:** veja a taxa de traces. Abaixo de 100%, parte dos eventos não aparece no Dynatrace, e isso não é defeito do fluxo.

## 2. Um envio, dois destinos

```text
aplicação → Collector → Prometheus/Mimir → Grafana
                      → Dynatrace
```

A aplicação envia uma vez, e o Collector distribui. Não coloque um segundo exportador na aplicação.

**Cuidado com a temporalidade.** O Prometheus e o Mimir esperam métrica cumulativa, que é o padrão do OpenTelemetry. O Dynatrace só aceita contador e histograma em delta.

| Destino das métricas | Na aplicação | No Collector |
|---|---|---|
| Só Mimir | padrão (cumulativa) | nada |
| Mimir e Dynatrace | padrão (cumulativa) | `cumulative_to_delta` só no pipeline do Dynatrace |
| Só Dynatrace | delta, ou conversão no Collector | conforme a escolha |

Trocar a aplicação para delta resolve o Dynatrace e pode quebrar os painéis do Grafana. Confirme os destinos em `docs/observabilidade.md` antes de mexer. O Collector costuma ser da plataforma: registre como pedido.

## 3. Envio que não atrapalha

- Exportação assíncrona e em lote. Nunca `SimpleSpanProcessor` nem `forceFlush()` no fluxo.
- Timeout curto e fila limitada, com descarte quando encher.
- O Collector não entra em readiness nem liveness.
- O flush do encerramento cabe no tempo que o pod tem para terminar.

## 4. Consultas

Ajuste os nomes aos que aparecem no seu ambiente: a exportação para Prometheus troca pontos por `_` e acrescenta sufixos.

Grafana (PromQL):

```text
# Mensagens por minuto, por resultado
sum by (resultado) (rate(mensageria_processamento_duracao_seconds_count{fluxo="$fluxo"}[$__rate_interval])) * 60

# p95 do processamento
histogram_quantile(0.95, sum by (le) (rate(mensageria_processamento_duracao_seconds_bucket{fluxo="$fluxo"}[$__rate_interval])))

# Parte das entregas com erro
sum(rate(mensageria_processamento_duracao_seconds_count{fluxo="$fluxo",resultado=~"falha|dlq"}[$__rate_interval]))
  / sum(rate(mensageria_processamento_duracao_seconds_count{fluxo="$fluxo"}[$__rate_interval]))
```

Some os contadores entre os pods e calcule percentil a partir dos buckets. Nunca faça média de percentil.

Dynatrace (DQL):

```text
// A vida de um evento
fetch spans, from: now() - 24h
| filter negocio.evento_id == "VALOR"
| fields start_time, span.name, negocio.fila, negocio.resultado, negocio.erro, duration, trace.id
| sort start_time asc

// Erros do fluxo, por motivo
fetch spans, from: now() - 2h
| filter negocio.fluxo == "VALOR" and span.status_code == "error"
| summarize total = count(), by: { negocio.fila, negocio.erro }
| sort total desc

// Consumo sem origem: sinal de contexto perdido
fetch spans, from: now() - 2h
| filter span.kind == "consumer" and isNull(span.parent_id)
| summarize total = count(), by: { service.name, span.name }
```

## 5. Como conferir

1. Testes de `references/codigo.md`, inclusive com a telemetria falhando.
2. Em desenvolvimento, processe uma mensagem válida, uma inválida, uma duplicada e uma reentregue.
3. Pare o Collector e processe outra: o fluxo precisa terminar normalmente.
4. No Grafana, veja o fluxo no painel. No Dynatrace, busque pelo ID do evento e responda às 10 perguntas da skill.

Segredos e tokens vêm de variável de ambiente ou cofre, nunca do `application.yml`.

## Fontes

- https://docs.dynatrace.com/docs/ingest-from/opentelemetry/otlp-api
- https://docs.dynatrace.com/docs/shortlink/opentelemetry-metrics-limitations
- https://docs.dynatrace.com/docs/semantic-dictionary/fields
- https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/
