# sdd-kit

Kit inicial de **SDD (spec-driven development)** para o GitHub Copilot, sem Spec Kit.
Aqui ficam os documentos e templates do projeto. Os agentes vêm do plugin `java-team-toolkit`.
O humano aprova cada etapa.

## O que tem aqui

```
repo/                               copie o conteúdo para a raiz da sua aplicação
├── .revisao/                       recebe o diff a revisar (fora do git)
├── docs/
│   ├── principios.md               regras que valem para toda história
│   ├── observabilidade.md          padrão da empresa, filas, valores e painéis
│   ├── reforma/_template-regra.md  uma regra de negócio por arquivo
│   └── fluxos/_template-fluxo.md   um fluxo existente por arquivo
└── specs/_templates/               spec.md, plan.md, tasks.md
```

## Instalação

1. Instale o plugin `java-team-toolkit` (veja o [README principal](../README.md)).
2. Copie os documentos, a partir da raiz deste repositório:

```shell
cp -Rn sdd-kit/repo/. /caminho/da/sua/aplicacao/
```

O `-n` evita sobrescrever arquivos que já existam na aplicação. Reinicie o Copilot CLI
e confira com `/agent` se `historia`, `dev`, `revisor` e `observabilidade` aparecem.

## Antes da primeira história

1. Ajuste `docs/principios.md` à realidade do time.
2. Escreva as regras do piloto a partir de `docs/reforma/_template-regra.md`
   (ex.: `RN-001.md`) e peça a validação de alguém de negócio.
3. Preencha `docs/observabilidade.md` com o padrão de observabilidade da empresa, as filas e os valores.
4. Descreva o fluxo envolvido a partir de `docs/fluxos/_template-fluxo.md`.

## Passo a passo

Abra uma sessão nova do Copilot em cada etapa. O estado fica nos arquivos, não no chat.

| # | Agente | O que pedir | O que você faz depois |
|---|---|---|---|
| 1 | `historia` | "Crie a spec 001-consulta-recebedor: <necessidade>" | Lê o rascunho |
| 2 | `historia` | "Refine a spec 001" | Responde às dúvidas, uma por vez |
| 3 | você | | Muda `spec.md` para `status: aprovado` |
| 4 | `dev` | "Planeje a 001" | Revisa e aprova `plan.md` e `tasks.md` |
| 5 | `dev` | "Implemente a T001 da 001" | Revisa o diff e faz o commit |
| 6 | | Repita o passo 5 para cada tarefa | |
| 7 | `revisor` | "Revise a 001" (gere o diff antes, veja abaixo) | Decide o que corrigir |
| 8 | você | | Abre o PR |

Para gerar o diff do passo 7, com as tarefas já commitadas:

```shell
git diff main...HEAD > .revisao/diff.patch
```

### Com o orquestrador

Os passos 5 a 7 podem ser feitos de uma vez, uma tarefa por vez. Escolha `orquestrador` e peça
"Conduza a T001 da 001". Ele chama `dev` e `revisor`, mostra diff, testes e achados, e para.
Você decide, faz o commit e só então pede a próxima.

## Aprovação

Só uma pessoa muda o cabeçalho para aprovado:

```yaml
status: aprovado
aprovado_por: nome
aprovado_em: 2026-01-15
```

Se um documento aprovado mudar, volte o status para `rascunho` e aprove de novo.

**Limite importante:** os agentes são instruídos a respeitar o status, mas instrução não é
trava. Para garantir de fato, use branch protection, CODEOWNERS em `specs/` e uma
verificação no CI.

## Cuidado com o conteúdo

Este repositório é público. Regras internas, nomes de sistemas, filas, contratos e dados
da empresa ficam só no repositório interno da aplicação, nunca aqui.
