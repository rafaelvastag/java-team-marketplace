# sdd-kit

Kit inicial de **SDD (spec-driven development)** para o GitHub Copilot, sem Spec Kit.
São três agentes e os templates que eles usam. O humano aprova cada etapa.

> Este diretório é isolado: não faz parte do plugin `java-team-toolkit` e não é instalado com ele.

## O que tem aqui

```
repo/                               copie o conteúdo para a raiz da sua aplicação
├── .github/agents/
│   ├── historia.agent.md           escreve e refina a história e os critérios
│   ├── dev.agent.md                planeja e implementa uma tarefa por vez
│   └── revisor.agent.md            compara o diff com a spec (não edita nada)
├── .revisao/                       recebe o diff a revisar (fora do git)
├── docs/
│   ├── principios.md               regras que valem para toda história
│   ├── reforma/_template-regra.md  uma regra de negócio por arquivo
│   └── fluxos/_template-fluxo.md   um fluxo existente por arquivo
└── specs/_templates/               spec.md, plan.md, tasks.md
```

## Instalação

A partir da raiz deste repositório:

```shell
cp -Rn sdd-kit/repo/. /caminho/da/sua/aplicacao/
```

O `-n` evita sobrescrever arquivos que já existam na aplicação. Reinicie o Copilot CLI
e confira com `/agent` se os três agentes aparecem.

Recomendado: instale também o plugin `java-team-toolkit`. O agente `dev` usa as skills
`arquitetura-hexagonal`, `java-spring-moderno` e `testes-gherkin` quando disponíveis.

## Antes da primeira história

1. Ajuste `docs/principios.md` à realidade do time.
2. Escreva as regras do piloto a partir de `docs/reforma/_template-regra.md`
   (ex.: `RN-001.md`) e peça a validação de alguém de negócio.
3. Descreva o fluxo envolvido a partir de `docs/fluxos/_template-fluxo.md`.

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
