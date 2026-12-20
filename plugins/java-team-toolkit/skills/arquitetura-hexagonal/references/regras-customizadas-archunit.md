# Teste ArchUnit — regras customizadas (RC-xx)

Implementa as regras de `regras-customizadas.md` com `verificação: archunit`.
Convenção: **um campo por regra, nome começando pelo ID** (`rc01_...`), para a falha no build
apontar direto para a regra documentada.

Troque `com.empresa.contexto` pelo pacote raiz do projeto. Ao criar uma regra nova (RC-11...),
adicione aqui um campo `@ArchTest` correspondente.

```java
package com.empresa.contexto.arquitetura;

import com.tngtech.archunit.base.DescribedPredicate;
import com.tngtech.archunit.core.domain.JavaClass;
import com.tngtech.archunit.core.domain.JavaPackage;
import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchCondition;
import com.tngtech.archunit.lang.ArchRule;
import com.tngtech.archunit.lang.ConditionEvents;
import com.tngtech.archunit.lang.SimpleConditionEvent;

import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.Set;
import java.util.UUID;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.classes;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noFields;
import static com.tngtech.archunit.library.GeneralCodingRules.NO_CLASSES_SHOULD_USE_FIELD_INJECTION;

@AnalyzeClasses(packages = "com.empresa.contexto", importOptions = ImportOption.DoNotIncludeTests.class)
class RegrasCustomizadasArchTest {

    // RC-01 — Injeção somente por construtor
    @ArchTest
    static final ArchRule rc01_injecaoPorConstrutor = NO_CLASSES_SHOULD_USE_FIELD_INJECTION
            .because("RC-01: injeção somente por construtor");

    @ArchTest
    static final ArchRule rc01_semValueEmCampo = noFields()
            .should().beAnnotatedWith("org.springframework.beans.factory.annotation.Value")
            .because("RC-01: use @ConfigurationProperties em vez de @Value em campo");

    // RC-02 — @Transactional só em adapter ou config
    @ArchTest
    static final ArchRule rc02_transactionalSoNaBorda = noClasses()
            .that().resideOutsideOfPackages("..adapter..", "..config..")
            .should().beAnnotatedWith("org.springframework.transaction.annotation.Transactional")
            .orShould().containAnyMethodsThat(
                    DescribedPredicate.describe("anotados com @Transactional",
                            m -> m.isAnnotatedWith("org.springframework.transaction.annotation.Transactional")))
            .because("RC-02: transação é detalhe de infraestrutura");

    // RC-03 — Exceções de domínio herdam de DomainException
    @ArchTest
    static final ArchRule rc03_excecoesDeDominio = classes()
            .that().resideInAPackage("..domain.exception..")
            .and().doNotHaveSimpleName("DomainException")
            .should().beAssignableTo(DescribedPredicate.describe("DomainException",
                    (JavaClass c) -> c.getSimpleName().equals("DomainException")))
            .because("RC-03: exceções de negócio herdam de DomainException");

    // RC-04 — Commands, queries, IDs e value objects são records
    @ArchTest
    static final ArchRule rc04_records = classes()
            .that().haveSimpleNameEndingWith("Command")
            .or().haveSimpleNameEndingWith("Query")
            .or().haveSimpleNameEndingWith("Id")
            .or().resideInAPackage("..domain.model.vo..")
            .should(serRecord())
            .because("RC-04: imutáveis e com igualdade por valor");

    // RC-05 — Controllers só conversam com casos de uso
    @ArchTest
    static final ArchRule rc05_controllers = classes()
            .that().haveSimpleNameEndingWith("Controller")
            .should().onlyDependOnClassesThat().resideInAnyPackage(
                    "..application.port.in..", "..domain..", "..adapter.in.web..",
                    "java..", "jakarta.validation..", "org.springframework..")
            .because("RC-05: controller não acessa service concreto nem infraestrutura");

    // RC-06 — Adapters de saída terminam com Adapter
    @ArchTest
    static final ArchRule rc06_sufixoAdapter = classes()
            .that().resideInAPackage("..adapter.out..")
            .and().implement(DescribedPredicate.describe("uma Port",
                    (JavaClass c) -> c.getSimpleName().endsWith("Port")))
            .should().haveSimpleNameEndingWith("Adapter")
            .because("RC-06: fica claro quem implementa cada porta");

    // RC-07 — Domínio não lê relógio nem gera UUID direto
    @ArchTest
    static final ArchRule rc07_dominioDeterministico = noClasses()
            .that().resideInAPackage("..domain..")
            .should().callMethod(LocalDateTime.class, "now")
            .orShould().callMethod(LocalDate.class, "now")
            .orShould().callMethod(Instant.class, "now")
            .orShould().callMethod(UUID.class, "randomUUID")
            .because("RC-07: tempo e ID entram por parâmetro (Clock) ou porta");

    // RC-08 — Sem logs no domínio
    @ArchTest
    static final ArchRule rc08_semLogNoDominio = noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAnyPackage("org.slf4j..", "java.util.logging..")
            .because("RC-08: log é preocupação de borda");

    // RC-09 — Nada de pacotes genéricos
    private static final Set<String> PACOTES_PROIBIDOS =
            Set.of("util", "utils", "common", "shared", "helper", "helpers");

    @ArchTest
    static final ArchRule rc09_semPacotesGenericos = classes()
            .should(new ArchCondition<JavaClass>("não ficar em pacote genérico " + PACOTES_PROIBIDOS) {
                @Override
                public void check(JavaClass c, ConditionEvents events) {
                    for (String parte : c.getPackageName().split("\\.")) {
                        if (PACOTES_PROIBIDOS.contains(parte)) {
                            events.add(SimpleConditionEvent.violated(c,
                                    c.getName() + " está no pacote genérico '" + parte + "'"));
                        }
                    }
                }
            })
            .because("RC-09: pacotes genéricos viram depósito sem dono");

    // ---------- utilitários ----------

    private static ArchCondition<JavaClass> serRecord() {
        return new ArchCondition<>("ser record") {
            @Override
            public void check(JavaClass c, ConditionEvents events) {
                boolean record = c.reflect().isRecord();
                if (!record) {
                    events.add(SimpleConditionEvent.violated(c, c.getName() + " não é record"));
                }
            }
        };
    }
}
```

## Observações

- `c.reflect()` carrega a classe real; funciona porque o teste roda com o código compilado no classpath.
- RC-06 é `alerta` no documento: se o time preferir não quebrar o build por ela, mova o campo para
  uma classe separada executada só no pipeline de qualidade, ou use `FreezingArchRule.freeze(...)`.
- Para regras de **um projeto específico**, crie `RegrasProjetoArchTest` no próprio repositório,
  seguindo a mesma convenção de ID, e documente em `docs/arquitetura/regras-customizadas.md`.
