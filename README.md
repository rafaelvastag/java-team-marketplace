# java-team-marketplace

Marketplace de plugins do time para o **GitHub Copilot CLI**.

## Plugin `java-team-toolkit`

| Skill | Para quê |
|---|---|
| `java-spring-moderno` | Java 21 + Spring Boot 4: virtual threads, resiliência (timeouts, Resilience4j), código limpo e simples, sem overengineering |
| `testes-gherkin` | Gera cenários Gherkin (pt-BR) e testes Cucumber JVM com Testcontainers e WireMock |
| `arquitetura-hexagonal` | Hexagonal estrita: pacotes, regras de dependência, portas, adapters e teste ArchUnit |
| `observabilidade` | Telemetria que nunca derruba o fluxo: métricas, spans, logs e painéis com OpenTelemetry, Grafana e Dynatrace |
| `diagramas-drawio` | Gera diagramas `.drawio` (fluxograma, sequência, visão hexagonal) a partir do código |

| Agente | Para quê |
|---|---|
| `historia` | Cria e refina a spec com critérios de aceite |
| `dev` | Planeja e implementa uma tarefa aprovada por vez |
| `revisor` | Compara o diff com a spec, somente leitura |
| `observabilidade` | Cria a observabilidade de fluxos novos e avalia os existentes |
| `orquestrador` | Roda `dev` e `revisor` em uma tarefa aprovada e para para a sua decisão |

Para criar outro agente, parta de [`sdd-kit/modelos/modelo.agent.md`](sdd-kit/modelos/modelo.agent.md).

Os agentes de história e desenvolvimento usam a estrutura de `docs/` e `specs/` que está em [`sdd-kit`](sdd-kit/README.md).

## Instalação

```shell
copilot plugin marketplace add <org>/<este-repo>
copilot plugin install java-team-toolkit@java-team-marketplace
```

Conferir dentro de uma sessão:

```
/skills list
```

Para testar uma alteração sem instalar nada, na pasta da sua aplicação:

```shell
copilot --plugin-dir /caminho/para/java-team-marketplace/plugins/java-team-toolkit
```

Para testar a instalação completa localmente:

```shell
copilot plugin marketplace add /caminho/para/java-team-marketplace
copilot plugin install java-team-toolkit@java-team-marketplace
```

## Habilitar por padrão num repositório

Em `.github/copilot/settings.json` do repositório da aplicação, declare o marketplace
e o plugin em `enabledPlugins` (veja o formato exato na documentação
"Finding and installing plugins for GitHub Copilot CLI").

## Como evoluir

1. Edite a skill em `plugins/java-team-toolkit/skills/<skill>/SKILL.md`.
2. Suba a `version` em `plugins/java-team-toolkit/plugin.json` **e** em `.github/plugin/marketplace.json`.
3. Abra PR; após o merge, cada pessoa atualiza com `copilot plugin update` (ou reinstala).
