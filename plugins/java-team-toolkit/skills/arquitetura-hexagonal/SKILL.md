---
name: arquitetura-hexagonal
description: Use ao criar, estruturar, revisar ou refatorar aplicações Java/Spring Boot seguindo arquitetura hexagonal (Ports and Adapters) de forma estrita — onde cada classe deve ficar, regras de dependência, portas de entrada e saída, adapters, mapeamentos e testes ArchUnit que garantem as regras.
---

# Arquitetura Hexagonal — versão estrita

Esta skill é **preciosista de propósito**. As regras abaixo não são sugestões:
se uma mudança viola alguma, ela está errada, mesmo que "funcione".

## O princípio

O **domínio e a aplicação são o centro** e não conhecem nada de fora.
Tudo que é tecnologia (HTTP, MongoDB, Kafka, Spring, Azure) é **adapter** e fica na borda.
As dependências apontam **sempre para dentro**.

```
adapter.in  ──►  application.port.in  ◄── application.service ──► application.port.out  ◄──  adapter.out
                                │                                      ▲
                                └──────────────►  domain  ◄────────────┘
```

## Estrutura de pacotes (obrigatória)

```
com.empresa.<contexto>
├── domain/                     # Núcleo. Java puro.
│   ├── model/                  # Entidades, agregados, value objects
│   ├── event/                  # Eventos de domínio
│   ├── exception/              # Exceções de negócio
│   └── service/                # Domain services (regra que não cabe numa entidade)
├── application/                # Orquestra casos de uso. Java puro.
│   ├── port/
│   │   ├── in/                 # Casos de uso (interfaces) + commands/queries
│   │   └── out/                # O que a aplicação precisa do mundo externo (interfaces)
│   └── service/                # Implementações dos casos de uso
├── adapter/
│   ├── in/
│   │   ├── web/                # Controllers REST, DTOs de request/response, mappers
│   │   └── messaging/          # Consumers Kafka/Service Bus, DTOs de mensagem, mappers
│   └── out/
│       ├── persistence/        # Documentos Mongo, repositories Spring Data, mappers
│       ├── messaging/          # Producers
│       └── http/               # Clientes de APIs externas, DTOs externos, mappers
└── config/                     # Wiring Spring (@Configuration, @Bean), propriedades
```

## Regras de dependência (invioláveis)

| Pacote | Pode depender de | NÃO pode depender de |
|---|---|---|
| `domain` | apenas `java.*` (e, se o time aprovar, uma lib de utilidade pura) | `application`, `adapter`, `config`, **Spring**, Jackson, Mongo, Jakarta, Lombok |
| `application` | `domain` | `adapter`, `config`, **Spring** (inclusive `@Service`, `@Transactional`, `@Component`) |
| `adapter.in` | `application.port.in`, `domain` (só para ler tipos retornados) | `application.service`, `adapter.out`, `application.port.out` |
| `adapter.out` | `application.port.out`, `domain` | `application.service`, `application.port.in`, `adapter.in` |
| `config` | tudo | — (só monta beans, sem regra de negócio) |

Consequências práticas:
- **Nenhuma anotação Spring em `domain` ou `application`.** Os beans dos services são criados em `config` com `@Bean`.
- Controller **nunca** chama service concreto, repository ou cliente HTTP: só a interface do caso de uso (`port.in`).
- Adapter de entrada não conhece adapter de saída, e vice-versa.
- Transação: se necessária, é responsabilidade de um decorator/adapter na borda ou configurada em `config` (ex.: `TransactionTemplate` envolvendo o caso de uso), nunca `@Transactional` dentro de `application`.

## Domínio

- Entidades com **comportamento**, não anêmicas. Regras e invariantes ficam dentro delas (ex.: `proposta.aprovar()`, não `proposta.setStatus(APROVADA)`).
- **Sem setters públicos.** Mudança de estado só por métodos com nome de negócio.
- Invariantes validadas no construtor/fábrica estática; objeto inválido não existe.
- **Value objects como records** (`Cpf`, `Dinheiro`, `PropostaId`) com validação no construtor compacto. Nada de `String`/`BigDecimal` cru para conceitos de negócio.
- IDs tipados (`record PropostaId(UUID valor)`).
- Exceções de negócio específicas em `domain.exception`, sem códigos HTTP.
- Domínio **não gera** ID com dependência externa nem lê relógio direto: receba `Clock`/IDs por parâmetro ou porta.
- Nenhuma anotação de persistência ou serialização (`@Document`, `@Id`, `@JsonProperty`) no domínio.

## Portas

### Entrada (`application.port.in`)
- **Uma interface por caso de uso**, nome no imperativo + `UseCase`: `CriarPropostaUseCase`, `ConsultarPropostaUseCase`.
- Um método público: `executar(Command)` / `executar(Query)`.
- Commands e queries são **records** em `port.in`, com validação de forma no construtor.
- Retorna tipo de domínio ou um record de resultado da aplicação — nunca DTO de adapter.

### Saída (`application.port.out`)
- Nomeadas pela **necessidade da aplicação**, não pela tecnologia: `PropostaRepository`/`SalvarPropostaPort`, `ConsultarLimitePort`, `PublicarEventoPort`. Nunca `MongoPropostaPort` ou `KafkaPort`.
- Recebem e devolvem **tipos de domínio**.
- Granularidade: prefira portas pequenas e focadas (ISP) a um "repositório deus".

## Services de aplicação (`application.service`)

- Implementam **uma** interface de `port.in`.
- Orquestram: carregam agregados pelas portas de saída, chamam comportamento do domínio, persistem, publicam eventos.
- **Não contêm regra de negócio** — regra fica no domínio. Se aparecer `if` de negócio aqui, mova para a entidade ou para um domain service.
- Dependem só de interfaces de `port.out` (injetadas por construtor).
- Classe sem anotação Spring:

```java
public final class CriarPropostaService implements CriarPropostaUseCase {

    private final ConsultarLimitePort consultarLimite;
    private final SalvarPropostaPort salvarProposta;
    private final PublicarEventoPort publicarEvento;
    private final Clock clock;

    public CriarPropostaService(ConsultarLimitePort consultarLimite,
                                SalvarPropostaPort salvarProposta,
                                PublicarEventoPort publicarEvento,
                                Clock clock) {
        this.consultarLimite = consultarLimite;
        this.salvarProposta = salvarProposta;
        this.publicarEvento = publicarEvento;
        this.clock = clock;
    }

    @Override
    public Proposta executar(CriarPropostaCommand comando) {
        var limite = consultarLimite.consultar(comando.clienteId());
        var proposta = Proposta.solicitar(comando.clienteId(), comando.valor(), limite, clock);
        salvarProposta.salvar(proposta);
        proposta.eventos().forEach(publicarEvento::publicar);
        return proposta;
    }
}
```

```java
@Configuration
class PropostaConfig {

    @Bean
    CriarPropostaUseCase criarPropostaUseCase(ConsultarLimitePort limite,
                                              SalvarPropostaPort salvar,
                                              PublicarEventoPort eventos,
                                              Clock clock) {
        return new CriarPropostaService(limite, salvar, eventos, clock);
    }
}
```

## Adapters

- Cada adapter tem **seus próprios modelos** (DTO de request/response, documento Mongo, payload de mensagem, DTO de API externa) e **seu próprio mapper**. Esses modelos nunca vazam para fora do pacote do adapter.
- Mapeamento **sempre na borda**, dentro do adapter. Mapper explícito (método estático ou classe simples). MapStruct é aceitável se o time já usa.
- Adapter de saída implementa a interface de `port.out` e traduz exceções técnicas (ex.: `MongoException`, `HttpServerErrorException`) em exceções definidas pela aplicação/domínio.
- Resiliência (timeout, retry, circuit breaker) mora no **adapter de saída** — o domínio não sabe que existe rede.
- Controllers: validam forma (Bean Validation), convertem para command, chamam o caso de uso, convertem resultado para response. Nada além disso.
- Tratamento de exceção HTTP (`@RestControllerAdvice` → `ProblemDetail`) fica em `adapter.in.web`.

## Testes por camada

- `domain`: testes unitários puros, sem Spring, sem mock — maior volume de testes do projeto.
- `application`: testes unitários do service com **fakes** das portas de saída (implementações em memória), preferidos a mocks.
- `adapter.out`: testes de integração com Testcontainers/WireMock.
- `adapter.in`: `@WebMvcTest` (ou teste de slice) com o caso de uso mockado.
- Ponta a ponta: cenários Gherkin (skill `testes-gherkin`).

## Validação com ArchUnit (obrigatória)

As regras desta skill são **verificadas pelo build**, não só pela revisão. Sempre que criar,
estruturar ou alterar código num projeto hexagonal:

1. **Verifique se os testes de arquitetura existem** em `src/test/java/<pacote-raiz>/arquitetura/`:
   - `ArquiteturaHexagonalTest.java` — regras base (template em `references/archunit.md`);
   - `RegrasCustomizadasArchTest.java` — regras do time (template em `references/regras-customizadas-archunit.md`).
   Se não existirem, **crie os dois primeiro**, trocando `com.empresa.contexto` pelo pacote raiz real e adicionando a dependência `archunit-junit5` (escopo `test`).
2. **Rode só os testes de arquitetura** antes de entregar:
   - Maven: `./mvnw test -Dtest='*ArchTest,ArquiteturaHexagonalTest'`
   - Gradle: `./gradlew test --tests '*ArchTest' --tests 'ArquiteturaHexagonalTest'`
3. **Se falhar, corrija o código, nunca a regra.** É proibido comentar, apagar, adicionar `@ArchIgnore` ou afrouxar uma regra para o build passar. Se a regra parecer errada para o caso, pare e explique ao usuário qual regra e por quê — a decisão de mudar é do time.
4. Em projeto legado com muitas violações, use `FreezingArchRule.freeze(...)` só com autorização explícita do usuário, para travar as violações existentes e impedir novas.
5. Ao final, informe: testes de arquitetura executados, resultado e o que foi corrigido.

## Regras customizadas do time

Além das regras desta skill, **sempre leia e aplique** as regras customizadas, nesta ordem
(a mais específica vence em caso de conflito):

1. `references/regras-customizadas.md` desta skill — regras do time, valem para todos os projetos;
2. `docs/arquitetura/regras-customizadas.md` no repositório do projeto, se existir — regras específicas daquele serviço.

Cada regra customizada tem um ID (`RC-xx`). Ao apontar uma violação, cite o ID. Regras marcadas
como `verificação: archunit` devem ter teste correspondente em `RegrasCustomizadasArchTest`; ao
encontrar uma regra assim sem teste, crie o teste.

## Erros que esta skill deve recusar ou apontar em revisão

- `@Service`, `@Component`, `@Transactional`, `@Autowired` em `domain` ou `application`.
- Entidade de domínio anotada com `@Document`/`@Entity`/Jackson.
- Controller injetando service concreto, repository ou cliente HTTP.
- DTO de request/response sendo passado para o caso de uso.
- Porta de saída com nome de tecnologia ou devolvendo documento Mongo/DTO externo.
- Regra de negócio dentro de controller, service de aplicação ou adapter.
- Setters públicos em entidades; entidades anêmicas.
- Pacote `util`/`common`/`shared` genérico acumulando código de várias camadas.
- Value object representado por tipo primitivo em assinatura de domínio.

## Checklist de revisão

- [ ] Cada classe está no pacote certo da tabela?
- [ ] `domain` e `application` compilam sem Spring no classpath?
- [ ] Cada caso de uso tem sua interface em `port.in` e uma implementação?
- [ ] Portas de saída nomeadas pela necessidade e tipadas com domínio?
- [ ] Mapeamentos feitos dentro dos adapters?
- [ ] `ArquiteturaHexagonalTest` e `RegrasCustomizadasArchTest` existem e passam?
- [ ] Nenhuma regra foi desabilitada ou afrouxada?
- [ ] Regras customizadas (`RC-xx`) do time e do projeto respeitadas?
