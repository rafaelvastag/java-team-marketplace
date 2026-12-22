---
name: observabilidade
description: Use ao criar, alterar ou revisar consumidores de fila, máquinas de estado, métricas, logs ou traces em aplicações Java/Spring Boot. Define o padrão do time com Micrometer, OpenTelemetry e Dynatrace — métricas de sucesso, falha e tempo por fila, métricas de transição de estado, tags permitidas e campos de log.
---

# Observabilidade: padrão do time

Toda fila consumida e toda transição de estado precisam responder, no Dynatrace:
deu certo ou não, em qual fluxo, em qual arranjo, em quanto tempo e por que falhou.

Código pronto: `references/codigo.md`. Configuração: `references/configuracao.md`.

## Métricas obrigatórias

| Métrica | Tipo | Quando | Tags |
|---|---|---|---|
| `mensageria.mensagens.processadas` | Counter | a cada tentativa de processar uma mensagem | `fila`, `fluxo`, `arranjo`, `contexto`, `resultado`, `erro` |
| `mensageria.processamento.duracao` | Timer | idem | `fila`, `fluxo`, `arranjo`, `contexto`, `resultado` |
| `negocio.estado.transicoes` | Counter | a cada transição tentada | `maquina`, `de`, `para`, `evento`, `fluxo`, `arranjo`, `resultado`, `motivo` |

Não crie uma métrica por fila, fluxo ou resultado: o nome é fixo e a variação vai nas tags.
Métrica nova só se a spec ou a pessoa pedir.

## Tags

| Tag | Valores |
|---|---|
| `fila` | nome lógico da fila, igual em todos os ambientes |
| `fluxo` | enum do projeto: processo de negócio que a mensagem alimenta |
| `arranjo` | enum do projeto: arranjo de pagamento |
| `contexto` | enum do projeto: contexto de negócio, conforme `docs/observabilidade.md` |
| `resultado` (fila) | `sucesso`, `falha`, `descartada` |
| `resultado` (transição) | `sucesso`, `rejeitada`, `erro` |
| `erro` | nome simples da exceção, ou `nenhum` |
| `motivo` | enum do projeto, ou `nenhum` |

Regras:

1. Valor de tag vem de **conjunto fechado** (enum). Cada combinação vira uma série e gera custo.
2. **Proibido em tag:** ID de mensagem, pagamento ou correlação, CPF/CNPJ, valor, data, texto de exceção.
3. Todas as tags estão sempre presentes. Sem valor conhecido, use `desconhecido`.
4. Os valores válidos de cada projeto ficam em `docs/observabilidade.md`. Se um valor não estiver lá, pergunte.
5. Não use o prefixo `dt.` em métricas: é reservado ao Dynatrace.

## Semântica dos resultados

- **`falha` é por tentativa.** Uma mensagem que falha 3 vezes e depois passa conta 3 falhas e 1 sucesso.
  Mensagem perdida se mede pela dead-letter do broker, não por esta métrica.
- **`descartada`** é a mensagem tratada sem efeito, como uma duplicada. Não é falha.
- **Transição `sucesso`** só é registrada **depois** de o novo estado estar persistido.
- **`rejeitada`** é a transição que a máquina não permite. **`erro`** é a permitida que falhou por causa técnica.
- A exceção é sempre propagada depois de registrada. Observabilidade nunca engole erro.

## Onde fica no código (hexagonal)

| O quê | Onde |
|---|---|
| Métricas de fila | `adapter.in.messaging`, em um único observador que envolve o consumidor |
| Métricas de transição | porta `application.port.out`, implementada em `adapter.out.observability` |
| Montagem dos beans | `config` |

`domain` e `application` nunca importam Micrometer, OpenTelemetry nem SLF4J.
Consumidor não chama `Counter` ou `Timer` diretamente.

## Logs

- Estruturados em JSON, com pares chave-valor (`log.atInfo().addKeyValue(...)`), não texto concatenado.
- Campos de toda mensagem processada: `evento`, `fila`, `fluxo`, `arranjo`, `contexto`, `resultado`, `erro`, `duracao_ms`.
- `trace_id` e `span_id` em todo log dentro de um processamento.
- IDs de correlação e de negócio vão **no log e no trace**, nunca na métrica.
- Nunca logar: conteúdo da mensagem, dado pessoal, dado de conta ou cartão, token e segredo.
- Uma linha de resultado por mensagem. Stack trace em um único ponto.
- Níveis: `INFO` resultado normal, `WARN` falha que será reprocessada ou transição rejeitada, `ERROR` exige ação humana.

## Traces

- Um trace por mensagem, continuando o contexto recebido do produtor nos headers.
- Ao publicar, propague o contexto. Não crie header próprio se o `traceparent` já for propagado.
- Não duplique spans que a instrumentação automática já gera.

## Checklist

- [ ] Toda fila consumida passa pelo observador?
- [ ] Sucesso, falha e descarte têm teste que confere as tags?
- [ ] Transição certa, rejeitada e com erro têm teste?
- [ ] Nenhuma tag tem valor aberto?
- [ ] Temporalidade delta configurada?
- [ ] Nenhum dado sensível em log, tag ou span?
