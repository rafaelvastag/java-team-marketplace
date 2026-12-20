# Templates — Cucumber JVM + Spring Boot 4

> Versões: use o BOM do Cucumber (`io.cucumber:cucumber-bom`) na última versão
> estável e deixe o Spring Boot gerenciar JUnit, Testcontainers, AssertJ e Awaitility.

## Dependências (Maven)

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.cucumber</groupId>
      <artifactId>cucumber-bom</artifactId>
      <version><!-- última versão estável --></version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-java</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-spring</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-junit-platform-engine</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.junit.platform</groupId>
    <artifactId>junit-platform-suite</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers-mongodb</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.wiremock.integrations</groupId>
    <artifactId>wiremock-spring-boot</artifactId>
    <version><!-- última versão estável --></version>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.awaitility</groupId>
    <artifactId>awaitility</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

> O nome do artefato do módulo Mongo do Testcontainers mudou entre versões
> (`mongodb` → `testcontainers-mongodb`). Use o que a versão gerenciada pelo Boot expõe.

## Runner

```java
package com.exemplo.bdd;

import org.junit.platform.suite.api.ConfigurationParameter;
import org.junit.platform.suite.api.IncludeEngines;
import org.junit.platform.suite.api.SelectClasspathResource;
import org.junit.platform.suite.api.Suite;

import static io.cucumber.junit.platform.engine.Constants.GLUE_PROPERTY_NAME;
import static io.cucumber.junit.platform.engine.Constants.PLUGIN_PROPERTY_NAME;

@Suite
@IncludeEngines("cucumber")
@SelectClasspathResource("features")
@ConfigurationParameter(key = GLUE_PROPERTY_NAME, value = "com.exemplo.bdd")
@ConfigurationParameter(key = PLUGIN_PROPERTY_NAME,
        value = "pretty, html:target/cucumber-report.html, json:target/cucumber.json")
class CucumberSuiteTest {
}
```

`src/test/resources/junit-platform.properties`:

```properties
cucumber.publish.quiet=true
cucumber.filter.tags=not @wip
```

## Configuração Spring + containers

```java
package com.exemplo.bdd;

import io.cucumber.spring.CucumberContextConfiguration;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.wiremock.spring.ConfigureWireMock;
import org.wiremock.spring.EnableWireMock;

@CucumberContextConfiguration
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Import(Containers.class)
@EnableWireMock({
        @ConfigureWireMock(name = "limite-api", baseUrlProperties = "LIMITE_API_URL")
})
class CucumberSpringConfig {
}
```

```java
package com.exemplo.bdd.support;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.context.annotation.Bean;
import org.testcontainers.mongodb.MongoDBContainer;

@TestConfiguration(proxyBeanMethods = false)
public class Containers {

    @Bean
    @ServiceConnection
    MongoDBContainer mongo() {
        return new MongoDBContainer("mongo:7");
    }
}
```

## Estado do cenário

```java
package com.exemplo.bdd.support;

import io.cucumber.spring.ScenarioScope;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Component;

@Component
@ScenarioScope
public class ContextoCenario {
    private String clienteId;
    private ResponseEntity<String> ultimaResposta;

    // getters/setters simples
}
```

## Steps

```java
package com.exemplo.bdd.steps;

import com.exemplo.bdd.support.ContextoCenario;
import io.cucumber.java.Before;
import io.cucumber.java.pt.Dado;
import io.cucumber.java.pt.Então;
import io.cucumber.java.pt.Quando;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.data.mongodb.core.MongoTemplate;
import org.springframework.web.client.RestClient;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static org.assertj.core.api.Assertions.assertThat;

public class PropostaSteps {

    private final ContextoCenario contexto;
    private final MongoTemplate mongo;
    private final RestClient api;

    public PropostaSteps(ContextoCenario contexto, MongoTemplate mongo,
                         @LocalServerPort int porta) {
        this.contexto = contexto;
        this.mongo = mongo;
        this.api = RestClient.builder().baseUrl("http://localhost:" + porta).build();
    }

    @Before
    public void limpar() {
        mongo.getDb().drop();
        resetAllRequests();
    }

    @Dado("que o cliente {string} é correntista ativo")
    public void clienteAtivo(String clienteId) {
        contexto.setClienteId(clienteId);
    }

    @Dado("que o serviço de limites está indisponível")
    public void limitesIndisponivel() {
        stubFor(get(urlPathMatching("/limites/.*"))
                .willReturn(aResponse().withStatus(503)));
    }

    @Quando("o cliente solicita uma proposta de R$ {string} em {int} parcelas")
    public void solicitaProposta(String valor, int parcelas) {
        // monta o request de negócio e chama a API; guarda a resposta no contexto
    }

    @Então("a proposta deve ser aprovada")
    public void propostaAprovada() {
        assertThat(contexto.getUltimaResposta().getStatusCode().value()).isEqualTo(201);
    }
}
```

> Para valores em reais, prefira registrar um `@ParameterType` (`{dinheiro}`) que
> converta "10.000,00" em `BigDecimal`, em vez de tratar como `{string}` em cada step.

```java
@ParameterType("\\d{1,3}(?:\\.\\d{3})*,\\d{2}")
public BigDecimal dinheiro(String valor) {
    return new BigDecimal(valor.replace(".", "").replace(",", "."));
}
```
