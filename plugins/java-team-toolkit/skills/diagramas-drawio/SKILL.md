---
name: diagramas-drawio
description: Use para gerar diagramas dos fluxos da aplicação no formato draw.io (diagrams.net) — arquivos .drawio com fluxogramas de casos de uso, diagramas de sequência entre componentes e visão hexagonal (adapters, portas e domínio), lendo o código do projeto para refletir o fluxo real.
---

# Diagramas de fluxo em draw.io

Gera arquivos **`.drawio`** (XML do diagrams.net) que abrem no draw.io desktop,
em app.diagrams.net ou na extensão do VS Code/IntelliJ, e podem ser editados à mão depois.

## Fluxo de trabalho

1. **Descubra o fluxo no código, não na imaginação.** Leia o controller/consumer de entrada, o caso de uso, as portas e os adapters envolvidos. Anote cada chamada externa (Mongo, Kafka, APIs) e cada desvio (validação, erro, fallback).
2. Escolha o tipo de diagrama (abaixo). Se o pedido não disser, faça **sequência** para um fluxo específico e **visão hexagonal** para a aplicação inteira.
3. Gere o XML seguindo o template e as regras de layout de `references/drawio-template.md`.
4. Salve em `docs/diagramas/<nome-do-fluxo>.drawio` (crie a pasta se não existir). Uma página (`<diagram>`) por fluxo dentro do mesmo arquivo quando forem fluxos relacionados.
5. Valide o XML (bem formado, IDs únicos, toda `edge` com `source` e `target` existentes). Se tiver Python disponível: `python3 -c "import xml.dom.minidom,sys; xml.dom.minidom.parse(sys.argv[1])" arquivo.drawio`.
6. Diga ao usuário onde salvou e liste, em uma linha, o que o diagrama cobre. Se algo do fluxo não ficou claro no código, liste como pendência em vez de inventar.

## Tipos de diagrama

### 1. Fluxograma do caso de uso
Passos de negócio e decisões de ponta a ponta.
- Início/fim: elipse. Passo: retângulo arredondado. Decisão: losango com a pergunta ("Limite suficiente?"). Saídas da decisão rotuladas "Sim"/"Não".
- Caminhos de erro em vermelho, terminando num fim de erro explícito.
- Fluxo de cima para baixo.

### 2. Diagrama de sequência
Interação entre componentes ao longo do tempo para um fluxo.
- Participantes (lifelines) da esquerda para a direita na ordem em que entram: Cliente → Controller → Caso de uso → Domínio → Adapters → Sistemas externos (Mongo, Kafka, APIs).
- Mensagens síncronas com seta cheia; respostas com seta tracejada; assíncronas (eventos) com seta aberta.
- Rotule com a ação de negócio + método quando ajudar: `executar(CriarPropostaCommand)`.
- Use frames `alt`/`opt` para erro, timeout, circuito aberto e fallback.

### 3. Visão hexagonal (arquitetura)
Mostra a aplicação no formato Ports and Adapters.
- Hexágono central com o **domínio** e, em volta dele, a camada de **aplicação** (casos de uso).
- Portas de entrada à esquerda do hexágono, portas de saída à direita.
- Adapters de entrada (REST, consumers) fora do hexágono à esquerda; adapters de saída (Mongo, producers, clientes HTTP) à direita; sistemas externos na extremidade.
- Setas sempre apontando **para dentro** nas dependências (adapter → porta).

## Convenções visuais do time

| Elemento | Cor de preenchimento | Borda |
|---|---|---|
| Ator / cliente externo | `#f5f5f5` | `#666666` |
| Adapter de entrada | `#dae8fc` | `#6c8ebf` |
| Caso de uso / aplicação | `#d5e8d4` | `#82b366` |
| Domínio | `#fff2cc` | `#d6b656` |
| Adapter de saída | `#e1d5e7` | `#9673a6` |
| Banco / fila / sistema externo | `#f8cecc` | `#b85450` |
| Caminho de erro (setas/textos) | — | `#b85450` |

- Fonte padrão, tamanho 12; títulos 14 em negrito.
- Nomes iguais aos do código (classe, tópico, coleção), para o diagrama servir de mapa.
- Legenda pequena no canto inferior quando houver mais de 3 cores.

## Regras do XML

- Estrutura `<mxfile><diagram><mxGraphModel><root>` com as células `0` e `1` obrigatórias (ver template).
- IDs **únicos e legíveis** (`ctrl-proposta`, `uc-criar`, `e1`, `e2`...), nunca aleatórios.
- Toda célula visível tem `parent="1"` (ou o id do container/swimlane em que está).
- Coordenadas em múltiplos de 10, sem sobreposição; espaçamento mínimo de 40px entre caixas.
- Arestas com `edgeStyle=orthogonalEdgeStyle` e `rounded=1` em fluxogramas e visão hexagonal.
- Texto com caracteres especiais escapado (`&amp;`, `&lt;`, `&gt;`, `&quot;`). Use `html=1` e `&lt;br&gt;` para quebra de linha.
- Não comprima o XML (`compressed="false"` ou omitido) — ele precisa ser legível e versionável no Git.
