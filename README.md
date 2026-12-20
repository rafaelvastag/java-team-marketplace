# java-team-marketplace

Marketplace de plugins do time para o **GitHub Copilot CLI**.

## Plugin `java-team-toolkit`

| Skill | Para quê |
|---|---|
| `java-spring-moderno` | Java 21 + Spring Boot 4: virtual threads, resiliência (timeouts, Resilience4j), código limpo e simples, sem overengineering |
| `testes-gherkin` | Gera cenários Gherkin (pt-BR) e testes Cucumber JVM com Testcontainers e WireMock |
| `arquitetura-hexagonal` | Hexagonal estrita: pacotes, regras de dependência, portas, adapters e teste ArchUnit |
| `diagramas-drawio` | Gera diagramas `.drawio` (fluxograma, sequência, visão hexagonal) a partir do código |

## Instalação

```shell
copilot plugin marketplace add <org>/<este-repo>
copilot plugin install java-team-toolkit@java-team-marketplace
```

Conferir dentro de uma sessão:

```
/skills list
```

Para testar localmente antes de publicar:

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
