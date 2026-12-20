# Teste ArchUnit — regras da arquitetura hexagonal

Dependência (versão mais recente estável do ArchUnit):

```xml
<dependency>
  <groupId>com.tngtech.archunit</groupId>
  <artifactId>archunit-junit5</artifactId>
  <version><!-- última versão estável --></version>
  <scope>test</scope>
</dependency>
```

Troque `com.empresa.contexto` pelo pacote raiz do projeto.

```java
package com.empresa.contexto.arquitetura;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.classes;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;
import static com.tngtech.archunit.library.Architectures.layeredArchitecture;
import static com.tngtech.archunit.library.dependencies.SlicesRuleDefinition.slices;

@AnalyzeClasses(packages = "com.empresa.contexto", importOptions = ImportOption.DoNotIncludeTests.class)
class ArquiteturaHexagonalTest {

    private static final String DOMAIN = "..domain..";
    private static final String APPLICATION = "..application..";
    private static final String PORT_IN = "..application.port.in..";
    private static final String PORT_OUT = "..application.port.out..";
    private static final String APP_SERVICE = "..application.service..";
    private static final String ADAPTER_IN = "..adapter.in..";
    private static final String ADAPTER_OUT = "..adapter.out..";
    private static final String CONFIG = "..config..";

    @ArchTest
    static final ArchRule camadas = layeredArchitecture()
            .consideringOnlyDependenciesInLayers()
            .layer("Domain").definedBy(DOMAIN)
            .layer("PortIn").definedBy(PORT_IN)
            .layer("PortOut").definedBy(PORT_OUT)
            .layer("AppService").definedBy(APP_SERVICE)
            .layer("AdapterIn").definedBy(ADAPTER_IN)
            .layer("AdapterOut").definedBy(ADAPTER_OUT)
            .layer("Config").definedBy(CONFIG)
            .whereLayer("AdapterIn").mayOnlyBeAccessedByLayers("Config")
            .whereLayer("AdapterOut").mayOnlyBeAccessedByLayers("Config")
            .whereLayer("AppService").mayOnlyBeAccessedByLayers("Config")
            .whereLayer("PortIn").mayOnlyBeAccessedByLayers("AdapterIn", "AppService", "Config")
            .whereLayer("PortOut").mayOnlyBeAccessedByLayers("AdapterOut", "AppService", "Config")
            .whereLayer("Config").mayNotBeAccessedByAnyLayer();

    @ArchTest
    static final ArchRule dominioSemDependenciasExternas = classes()
            .that().resideInAPackage(DOMAIN)
            .should().onlyDependOnClassesThat()
            .resideInAnyPackage(DOMAIN, "java..")
            .because("o domínio é Java puro");

    @ArchTest
    static final ArchRule dominioNaoConheceAplicacao = noClasses()
            .that().resideInAPackage(DOMAIN)
            .should().dependOnClassesThat().resideInAnyPackage(APPLICATION, "..adapter..", CONFIG);

    @ArchTest
    static final ArchRule aplicacaoSemFrameworks = noClasses()
            .that().resideInAPackage(APPLICATION)
            .should().dependOnClassesThat().resideInAnyPackage(
                    "org.springframework..", "jakarta.persistence..", "org.bson..",
                    "com.mongodb..", "com.fasterxml.jackson..", "lombok..")
            .because("a aplicação não conhece frameworks");

    @ArchTest
    static final ArchRule adaptersNaoSeConhecem = noClasses()
            .that().resideInAPackage(ADAPTER_IN)
            .should().dependOnClassesThat().resideInAPackage(ADAPTER_OUT);

    @ArchTest
    static final ArchRule adaptersSaidaNaoConhecemEntrada = noClasses()
            .that().resideInAPackage(ADAPTER_OUT)
            .should().dependOnClassesThat().resideInAPackage(ADAPTER_IN);

    @ArchTest
    static final ArchRule portasDeSaidaSaoInterfaces = classes()
            .that().haveSimpleNameEndingWith("Port")
            .should().beInterfaces()
            .andShould().resideInAPackage(PORT_OUT);

    @ArchTest
    static final ArchRule casosDeUsoNomeados = classes()
            .that().resideInAPackage(PORT_IN)
            .and().areInterfaces()
            .should().haveSimpleNameEndingWith("UseCase");

    @ArchTest
    static final ArchRule servicesImplementamCasoDeUso = classes()
            .that().resideInAPackage(APP_SERVICE)
            .and().areNotInterfaces()
            .should().implement(com.tngtech.archunit.base.DescribedPredicate.describe(
                    "uma interface de port.in",
                    (com.tngtech.archunit.core.domain.JavaClass c) ->
                            c.getPackageName().contains("application.port.in")));

    @ArchTest
    static final ArchRule semCiclos = slices()
            .matching("com.empresa.contexto.(*)..")
            .should().beFreeOfCycles();
}
```

> Se a regra `servicesImplementamCasoDeUso` ficar verbosa para o time, substitua por
> uma convenção de nome (`haveSimpleNameEndingWith("Service")`) e uma revisão manual.
