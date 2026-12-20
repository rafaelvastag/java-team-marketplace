---
name: testes-gherkin
description: Use para gerar testes automatizados de aplicações Java/Spring Boot em formato BDD — cenários Gherkin (.feature) a partir de histórias ou critérios de aceite, step definitions com Cucumber JVM, Testcontainers (MongoDB, Kafka) e WireMock para dependências externas.
---

# Testes automatizados com Gherkin (Cucumber JVM + Spring Boot)

Os cenários Gherkin são a **especificação executável** da história. Eles descrevem
comportamento de negócio, não implementação.

## Fluxo de trabalho

1. **Leia a história / critérios de aceite.** Se não houver critérios claros, liste as dúvidas antes de escrever cenários — não invente regra de negócio.
2. **Escreva os `.feature` primeiro** e mostre-os para validação antes dos steps.
3. Implemente os **step definitions** reaproveitando steps existentes (procure em `src/test/java/**/steps` antes de criar um novo).
4. Rode os testes (`./mvnw verify` ou `./gradlew test`) e corrija até ficarem verdes.
5. Cubra: caminho feliz, regras de validação, **falhas de dependências externas** (timeout, 5xx, circuito aberto) e casos de borda citados na história.

## Regras de escrita do Gherkin

- Idioma: português, com `# language: pt` na primeira linha (palavras-chave `Funcionalidade`, `Contexto`, `Cenário`, `Esquema do Cenário`, `Exemplos`, `Dado`, `Quando`, `Então`, `E`, `Mas`). Se o repositório já usa inglês, siga o repositório.
- **Linguagem de negócio**, declarativa. Proibido falar de JSON, endpoint, tabela, clique ou classe no texto do cenário.
  - Ruim: `Quando faço POST em /v1/propostas com o body {...}`
  - Bom: `Quando o cliente solicita uma proposta de R$ 10.000,00 em 12 parcelas`
- **Um comportamento por cenário.** Um único `Quando` por cenário.
- `Dado` = estado anterior; `Quando` = ação; `Então` = resultado observável.
- `Contexto` só para pré-condições realmente comuns a todos os cenários do arquivo.
- `Esquema do Cenário` + `Exemplos` para variações de dados da mesma regra (limites, faixas).
- Títulos de cenário descrevem a regra: `Cenário: Proposta acima do limite é recusada`.
- Tags: `@smoke`, `@regressao`, `@integracao-externa`, e o ID da história (ex.: `@HIST-1234`).
- Cenários independentes: nenhum depende da execução de outro.

### Exemplo

```gherkin
# language: pt
@HIST-1234
Funcionalidade: Solicitação de proposta de crédito
  Para contratar crédito
  Como cliente correntista
  Quero solicitar uma proposta e saber na hora se foi aprovada

  Contexto:
    Dado que o cliente "12345" é correntista ativo

  @smoke
  Cenário: Proposta dentro do limite é aprovada
    Dado que o cliente possui limite pré-aprovado de R$ 20.000,00
    Quando o cliente solicita uma proposta de R$ 10.000,00 em 12 parcelas
    Então a proposta deve ser aprovada
    E o evento de proposta aprovada deve ser publicado

  Esquema do Cenário: Proposta acima do limite é recusada
    Dado que o cliente possui limite pré-aprovado de R$ <limite>
    Quando o cliente solicita uma proposta de R$ <valor> em 12 parcelas
    Então a proposta deve ser recusada com o motivo "LIMITE_INSUFICIENTE"

    Exemplos:
      | limite    | valor     |
      | 5.000,00  | 5.000,01  |
      | 0,00      | 100,00    |

  @integracao-externa
  Cenário: Serviço de limites indisponível
    Dado que o serviço de limites está indisponível
    Quando o cliente solicita uma proposta de R$ 10.000,00 em 12 parcelas
    Então a solicitação deve falhar informando indisponibilidade temporária
    E nenhuma proposta deve ser gravada
```

## Estrutura do projeto de teste

```
src/test/
├── java/<pacote>/bdd/
│   ├── CucumberSuiteTest.java          # runner JUnit Platform
│   ├── CucumberSpringConfig.java       # @CucumberContextConfiguration + @SpringBootTest
│   ├── support/
│   │   ├── Containers.java             # Testcontainers (Mongo, Kafka)
│   │   ├── ContextoCenario.java        # estado do cenário (@ScenarioScope)
│   │   └── WireMockSupport.java
│   └── steps/
│       ├── PropostaSteps.java
│       └── LimiteSteps.java
└── resources/
    ├── features/proposta/solicitar-proposta.feature
    └── junit-platform.properties
```

Templates prontos de runner, configuração Spring, Testcontainers, steps e dependências Maven estão em `references/templates.md` — use-os como base.

## Regras dos step definitions

- Steps **finos**: traduzem a frase em chamadas; sem lógica de negócio no step.
- Use **Cucumber Expressions** (`{string}`, `{int}`, parâmetros customizados como `{dinheiro}`), não regex, salvo necessidade.
- Estado compartilhado entre steps num bean `@ScenarioScope` (ex.: `ContextoCenario`), nunca em campo `static`.
- Teste pela **borda real**: chame a API HTTP (`RestClient`/`MockMvcTester`/`WebTestClient`) ou o consumidor da fila — não chame o service direto, a não ser que o cenário seja explicitamente de domínio.
- Banco e mensageria reais via **Testcontainers** (`@ServiceConnection`); sistemas externos HTTP via **WireMock**. Não use mock de repositório em teste BDD.
- Limpe o estado no `@Before`/`@After` do Cucumber (coleções do Mongo, stubs do WireMock).
- Asserções com **AssertJ**; para eventos assíncronos, use **Awaitility** (nunca `Thread.sleep`).
- Para validar resiliência: stub do WireMock com `withFixedDelay` (timeout) ou status 503, e verifique o comportamento esperado (erro claro, nenhum efeito colateral).

## Checklist

- [ ] Cada critério de aceite tem pelo menos um cenário?
- [ ] Cenários em linguagem de negócio, sem detalhes técnicos?
- [ ] Falhas de integração cobertas?
- [ ] Steps reaproveitados, sem duplicação?
- [ ] Testes rodam isolados e verdes localmente com `./mvnw verify`?
