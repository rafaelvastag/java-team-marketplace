---
name: java-spring-moderno
description: Use ao escrever, revisar ou refatorar código Java 21 com Spring Boot 4 — APIs REST, serviços, clientes HTTP, integrações com MongoDB/Kafka. Aplica virtual threads, resiliência (timeouts, retry, circuit breaker) e código limpo e simples, sem overengineering.
---

# Java 21 + Spring Boot 4 — padrão do time

Objetivo: código **simples, legível e resiliente**, que roda bem em virtual threads.
Na dúvida entre "elegante" e "óbvio", escolha o óbvio.

## Baseline de versões

- **Java 21 (LTS)**. Não use preview features (`--enable-preview`), como Structured Concurrency ou String Templates.
- **Spring Boot 4.x** (última versão estável; na criação desta skill era a 4.2). Antes de fixar versão num `pom.xml` novo, confira a última em https://spring.io/projects/spring-boot.
- Não adicione dependência nova sem necessidade clara. Prefira o que o Spring Boot já gerencia.

## Regra nº 1: não invente o que não foi pedido

- Implemente **exatamente** o que a história/tarefa pede. Nada de regras de negócio, campos, endpoints, camadas ou "melhorias futuras" não solicitados.
- Não crie interfaces com uma única implementação "para o futuro" (exceção: portas da arquitetura hexagonal — ver skill `arquitetura-hexagonal`).
- Não crie factories, builders genéricos, strategies ou abstrações antes de existirem pelo menos dois casos reais.
- Se faltar informação para decidir uma regra, **pergunte** ou deixe um `// TODO(decisão):` explícito — não decida sozinho.
- Diffs pequenos. Um PR = um propósito.

## Virtual threads (padrão ligado)

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

Com isso, Tomcat, `@Async`, `@Scheduled` e os clientes HTTP auto-configurados usam virtual threads. Regras:

1. **Código bloqueante e imperativo é o padrão.** Não use WebFlux/Reactor só por performance — com virtual threads o modelo bloqueante escala e é mais fácil de ler e depurar.
2. **Evite `synchronized` em trechos que fazem I/O** (no Java 21 isso "prende" a virtual thread à carrier thread — pinning). Use `ReentrantLock`:
   ```java
   private final ReentrantLock lock = new ReentrantLock();

   void atualizar() {
       lock.lock();
       try {
           // I/O aqui é seguro
       } finally {
           lock.unlock();
       }
   }
   ```
3. **Nunca faça pool de virtual threads.** Para executar tarefas em paralelo, use `Executors.newVirtualThreadPerTaskExecutor()` num try-with-resources:
   ```java
   try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
       var cliente = executor.submit(() -> clientePort.buscar(id));
       var limite  = executor.submit(() -> limitePort.consultar(id));
       return new Resumo(cliente.get(), limite.get());
   }
   ```
4. **Limite concorrência contra recursos escassos com `Semaphore`**, não com tamanho de pool (ex.: no máximo 20 chamadas simultâneas a um sistema legado).
5. **`ThreadLocal`**: evite guardar objetos grandes ou caros; virtual threads são milhões. Para contexto de requisição, prefira passar parâmetros explicitamente.
6. Pools de conexão (MongoDB, JDBC, HTTP) continuam tendo limites — dimensione-os, pois agora mais requisições chegam até eles ao mesmo tempo.
7. Para diagnosticar pinning em teste/homologação: `-Djdk.tracePinnedThreads=short`.

## Resiliência — toda chamada externa é protegida

Toda chamada para fora do processo (HTTP, banco, fila) tem, **no mínimo, timeout**. Sem timeout não há resiliência.

### Cliente HTTP

- Use `RestClient` ou **HTTP Service Clients** (`@HttpExchange` em interface). **Não use `RestTemplate`** (depreciado no Spring Boot 4.2).
- Um cliente por sistema externo, com `baseUrl` e timeouts vindos de configuração.

```java
@HttpExchange("/clientes")
public interface ClienteApi {
    @GetExchange("/{id}")
    ClienteResponse buscar(@PathVariable String id);
}
```

```yaml
spring:
  http:
    serviceclient:
      cliente-api:
        base-url: ${CLIENTE_API_URL}
        connect-timeout: 2s
        read-timeout: 3s
```

> Confira os nomes exatos das propriedades na documentação da versão do Boot em uso.

### Circuit breaker, retry, bulkhead — Resilience4j

```xml
<dependency>
  <groupId>io.github.resilience4j</groupId>
  <artifactId>resilience4j-spring-boot4</artifactId>
  <version><!-- última versão; 2.4.0 na criação desta skill --></version>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-aspectj</artifactId>
</dependency>
```

```java
@CircuitBreaker(name = "cliente-api", fallbackMethod = "clienteIndisponivel")
@Retry(name = "cliente-api")
public Cliente buscar(String id) {
    return mapper.toDomain(clienteApi.buscar(id));
}

private Cliente clienteIndisponivel(String id, Throwable causa) {
    throw new ClienteIndisponivelException(id, causa);
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      cliente-api:
        sliding-window-size: 20
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 5
  retry:
    instances:
      cliente-api:
        max-attempts: 3
        wait-duration: 200ms
        enable-exponential-backoff: true
        retry-exceptions:
          - java.net.SocketTimeoutException
          - org.springframework.web.client.ResourceAccessException
```

Regras:
- **Só faça retry de operações idempotentes** (GET, ou POST com chave de idempotência). Nunca retry em 4xx.
- Ordem efetiva: Retry envolve CircuitBreaker — circuito aberto não deve gerar novas tentativas.
- **Fallback não pode mentir**: não devolva dado falso ou vazio como se fosse sucesso. Ou há um valor degradado legítimo (cache, padrão definido pelo negócio), ou lance exceção de domínio clara.
- Para retry simples sem circuit breaker, o Spring Framework 7 já traz `@Retryable` e `@ConcurrencyLimit` nativos (`@EnableResilientMethods`) — não adicione Resilience4j só para isso.
- Exponha métricas via Actuator/Micrometer (`/actuator/health`, `/actuator/circuitbreakers`).

### Mensageria e consistência

- Consumidores devem ser **idempotentes** (chave de deduplicação persistida).
- Dead-letter topic para mensagens que falharam após as tentativas.
- Para "gravar no banco + publicar evento", use **Outbox**, não duas escritas soltas.

## Código limpo e simples

- **Records** para DTOs, comandos, eventos e value objects imutáveis.
- **Sealed interfaces + pattern matching em `switch`** para modelar alternativas fechadas (resultado, status, tipos de evento) em vez de hierarquias abertas ou `instanceof` encadeado.
- `var` quando o tipo é óbvio pela linha. Nunca quando esconde o tipo.
- Injeção **por construtor**, campos `final`. Nunca `@Autowired` em campo.
- Métodos curtos, nomes que dizem a intenção. Comentário explica o **porquê**, não o quê.
- Sem `Optional` como parâmetro ou campo; só como retorno.
- Sem `null` retornado de método público — use `Optional`, coleção vazia ou exceção.
- Exceções: crie exceções de negócio específicas; trate tudo num `@RestControllerAdvice` devolvendo **`ProblemDetail`** (RFC 9457).
- Validação de entrada com Bean Validation (`@Valid`, `@NotBlank`...) na borda.
- Configuração tipada com `@ConfigurationProperties` + record, nunca `@Value` espalhado.
- Lombok: evite; records cobrem a maioria dos casos. Se o projeto já usa, mantenha consistente.
- Logs estruturados, sem dados sensíveis (CPF, cartão, token). Com `trace_id`, conforme a skill `observabilidade`.

### Exemplo de controller enxuto

```java
@RestController
@RequestMapping("/v1/propostas")
class PropostaController {

    private final CriarPropostaUseCase criarProposta;

    PropostaController(CriarPropostaUseCase criarProposta) {
        this.criarProposta = criarProposta;
    }

    @PostMapping
    ResponseEntity<PropostaResponse> criar(@Valid @RequestBody CriarPropostaRequest request) {
        var proposta = criarProposta.executar(request.toCommand());
        return ResponseEntity
                .created(URI.create("/v1/propostas/" + proposta.id()))
                .body(PropostaResponse.from(proposta));
    }
}
```

## MongoDB

- `MongoTemplate` ou Spring Data repositories — escolha um padrão por projeto e mantenha.
- Para atualizações concorrentes, use `@Version` (optimistic locking) ou update atômico com condição no filtro; nunca "lê, altera em memória, salva" sem controle.
- Índices declarados explicitamente (migration ou `@Indexed` + criação controlada), nunca só por acaso.

## Checklist antes de entregar

- [ ] Fez só o que foi pedido? Nenhuma regra ou abstração inventada?
- [ ] Toda chamada externa tem timeout? Retry só em operação idempotente?
- [ ] Nenhum `synchronized` envolvendo I/O? Nenhum pool de virtual threads?
- [ ] Erros devolvem `ProblemDetail` coerente?
- [ ] Testes cobrindo o caminho feliz e as falhas de integração (ver skill `testes-gherkin`)?
- [ ] Nada de `RestTemplate`, `@Autowired` em campo ou preview feature?
