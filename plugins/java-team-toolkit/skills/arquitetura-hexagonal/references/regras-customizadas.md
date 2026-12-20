# Regras customizadas do time — arquitetura hexagonal

Este arquivo é **do time**: edite à vontade para registrar decisões que valem para todos os projetos.
A skill lê este arquivo e aplica as regras em toda criação, refatoração e revisão.

Projetos podem ter regras próprias em `docs/arquitetura/regras-customizadas.md` (mesmo formato).
Em conflito, a regra do projeto vence.

## Como escrever uma regra

```
### RC-xx — Título curto
- **Severidade:** bloqueante | alerta
- **Verificação:** archunit | revisão
- **Regra:** o que deve (ou não deve) acontecer.
- **Por quê:** motivo da decisão (1–2 linhas).
- **Exemplo certo / errado:** opcional.
```

- `bloqueante`: a skill não entrega código que viole a regra.
- `alerta`: a skill aponta a violação e explica, mas pode seguir se o usuário pedir.
- `archunit`: precisa existir teste em `RegrasCustomizadasArchTest` com o mesmo ID no nome do campo (ex.: `rc01_...`).
- `revisão`: não dá para automatizar; a skill confere ao revisar o código.

---

## Regras

### RC-01 — Injeção somente por construtor
- **Severidade:** bloqueante
- **Verificação:** archunit
- **Regra:** nenhum campo anotado com `@Autowired`, `@Inject` ou `@Value`.
- **Por quê:** dependências explícitas, classes testáveis sem Spring.

### RC-02 — Sem `@Transactional` fora dos adapters e da config
- **Severidade:** bloqueante
- **Verificação:** archunit
- **Regra:** `@Transactional` só pode aparecer em `adapter..` ou `config..`.
- **Por quê:** transação é detalhe de infraestrutura.

### RC-03 — Exceções de domínio herdam de `DomainException`
- **Severidade:** bloqueante
- **Verificação:** archunit
- **Regra:** toda classe em `domain.exception` estende `DomainException` (que estende `RuntimeException`).
- **Por quê:** um único ponto para o `@RestControllerAdvice` traduzir erros de negócio.

### RC-04 — Value objects, commands e queries são records
- **Severidade:** bloqueante
- **Verificação:** archunit
- **Regra:** classes com sufixo `Command`, `Query` ou `Id`, e classes em `domain.model.vo`, são `record`.
- **Por quê:** imutabilidade e igualdade por valor sem boilerplate.

### RC-05 — Controllers só conversam com casos de uso
- **Severidade:** bloqueante
- **Verificação:** archunit
- **Regra:** classes com sufixo `Controller` só dependem de `port.in`, `domain` e do próprio pacote `adapter.in.web`.
- **Por quê:** controller não orquestra nem acessa infraestrutura.

### RC-06 — Adapters de saída com sufixo `Adapter`
- **Severidade:** alerta
- **Verificação:** archunit
- **Regra:** classes em `adapter.out` que implementam uma `Port` terminam com `Adapter` (ex.: `PropostaMongoAdapter`).
- **Por quê:** fica óbvio quem implementa cada porta.

### RC-07 — Domínio não lê relógio nem gera UUID direto
- **Severidade:** bloqueante
- **Verificação:** archunit
- **Regra:** `domain` não chama `LocalDateTime.now()`, `Instant.now()`, `LocalDate.now()` sem `Clock`, nem `UUID.randomUUID()`.
- **Por quê:** domínio determinístico e testável; tempo e ID entram por parâmetro ou porta.

### RC-08 — Sem logs no domínio
- **Severidade:** alerta
- **Verificação:** archunit
- **Regra:** `domain` não depende de `org.slf4j` nem `java.util.logging`.
- **Por quê:** log é preocupação de borda; o domínio comunica fatos por eventos e exceções.

### RC-09 — Nada de pacotes genéricos
- **Severidade:** bloqueante
- **Verificação:** archunit
- **Regra:** não existem pacotes `util`, `utils`, `common`, `shared`, `helper` ou `helpers`.
- **Por quê:** viram depósito de código sem dono que atravessa camadas.

### RC-10 — Um caso de uso por história, sem regras inventadas
- **Severidade:** bloqueante
- **Verificação:** revisão
- **Regra:** cada caso de uso implementa apenas o que a história descreve. Campos, validações, estados ou integrações não descritos não entram; dúvidas viram pergunta ou `// TODO(decisão):`.
- **Por quê:** evitar regras de negócio e decisões arquiteturais não pedidas.

<!-- Adicione novas regras abaixo, seguindo o próximo ID livre (RC-11, RC-12, ...). -->
