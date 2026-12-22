# Configuração: OpenTelemetry e Dynatrace

## 1. Descubra como a aplicação é instrumentada

Procure nas dependências, no Dockerfile, no manifesto do Kubernetes e nas variáveis `OTEL_*`.
Use **um** caminho para métricas da aplicação. Dois ao mesmo tempo podem duplicar dados.

| Caminho | Sinal |
|---|---|
| Starter do Spring | `spring-boot-starter-opentelemetry` ou `micrometer-registry-otlp` |
| Agente Java do OpenTelemetry | `-javaagent:opentelemetry-javaagent.jar` |
| Starter da comunidade OpenTelemetry | `opentelemetry-spring-boot-starter` |
| Dynatrace OneAgent | injetado pelo operador ou pela imagem |

Se houver mais de um, ou nenhum, pare e pergunte. Não troque a instrumentação por conta própria.

## 2. Temporalidade delta (obrigatória)

O Dynatrace só aceita contadores e histogramas OTLP em **delta**. O padrão do Micrometer é cumulativo,
e nesse caso as métricas são rejeitadas.

Com o exportador OTLP do Micrometer (starter do Spring), enviando para um Collector:

```yaml
management:
  otlp:
    metrics:
      export:
        url: ${OTLP_METRICS_URL:http://localhost:4318/v1/metrics}
        aggregation-temporality: delta
```

Prefira a propriedade à variável de ambiente: há relato de que o Spring Boot ignorava
`OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE`
(https://github.com/spring-projects/spring-boot/issues/47646). Confira na versão usada.

Com o agente Java do OpenTelemetry:

```
OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
OTEL_INSTRUMENTATION_MICROMETER_ENABLED=true
```

A segunda variável liga a ponte que exporta as métricas do Micrometer pelo agente.

Atenção: se o Dynatrace Operator injeta a configuração OTLP, definir qualquer
`OTEL_EXPORTER_OTLP_*` no container faz com que ele deixe de injetar as demais. Confirme antes com a plataforma.

## 3. Histogramas

- Use os limites (`serviceLevelObjectives`) do código de referência. Ajuste ao tempo real do fluxo.
- **Não use** `publishPercentiles(...)`: ele exporta no formato Summary, que o Dynatrace não aceita.
- Os percentis são calculados no Dynatrace a partir dos buckets.

## 4. Identificação do serviço

`service.name`, versão e ambiente são atributos de recurso, não tags em cada métrica.

## 5. Logs em JSON

```yaml
logging:
  structured:
    format:
      console: ecs
```

Confira se `trace_id` e `span_id` chegam ao Dynatrace com esses nomes e se o log aparece ligado ao trace.
Se já houver um formato exigido pela plataforma, use o dela.

## 6. Como conferir

1. Teste automatizado com `SimpleMeterRegistry`, verificando nomes e tags.
2. Em desenvolvimento, processe uma mensagem válida, uma inválida e uma duplicada.
3. No Dynatrace, busque as três métricas e filtre por `fluxo` e `arranjo`.
4. Se não aparecerem, procure rejeição por `UNSUPPORTED_METRIC_TYPE_MONOTONIC_CUMULATIVE_SUM`: é falta de delta.

Segredos e tokens vêm de variável de ambiente ou cofre, nunca do `application.yml`.

## Fontes

- https://docs.dynatrace.com/docs/ingest-from/extend-dynatrace/extend-metrics/ingestion-methods/micrometer/otlp-registry
- https://docs.dynatrace.com/docs/ingest-from/opentelemetry/otlp-api/about-metrics-ingest
- https://docs.micrometer.io/micrometer/reference/implementations/otlp
