# Coding Standards

> Lido pela skill `code-review` (eixo Standards). Uma regra documentada aqui vale mais que o baseline de code smells da revisão.
> Troque `com.example` pelo pacote base do projeto.

## 1. Stack

- Java 25+, Spring Boot, Gradle Kotlin DSL com Gradle Wrapper.
- JUnit 5, AssertJ ou asserts do JUnit, Mockito só quando necessário, ArchUnit para a arquitetura.
- Lombok só com benefício concreto. SLF4J para logging.
- Dependência nova exige justificativa e verificação de compatibilidade de versão.
- Código, nomes de teste, pacotes e contratos públicos em inglês.

## 2. Arquitetura: package by component (Simon Brown)

Um **componente** agrupa funcionalidades relacionadas atrás de uma interface pública pequena. Os componentes do projeto estão em `docs/architecture.md`.

### Regras

- **Um componente = um pacote.** O nome do pacote é o nome do componente no diagrama, e ambos seguem o `GLOSSARY.md`.
- **Só o subpacote `api` é público.** Ele contém a interface `<Feature>Component` e os tipos de entrada e saída. Todo o resto é package-private.
- **Nenhum acesso a classes internas de outro componente.** Um componente usa outro apenas pelo `api` dele.
- **Regra de negócio e acesso a dados ficam dentro do componente.** Controllers, consumers e clientes externos ficam fora e usam o `api`.
- **Classes que o Spring exige públicas** (configuração, beans) podem ser públicas, mas não fazem parte da API suportada.
- **Não crie componente, módulo Gradle ou abstração por antecipação.** Toda fronteira nova precisa de um motivo em `docs/architecture.md` ou num ADR.
- **Mudanças incompatíveis no `api`** exigem aprovação e um ADR. Para parâmetros novos, prefira opcional com fallback para o comportamento atual.

### Estrutura de referência

```text
com/example/<component>/
  api/
    <Feature>Component.java      // interface pública = seam dos testes
    <Feature>Request.java
    <Feature>Response.java
  <Feature>ComponentImpl.java    // package-private
  <Feature>Service.java          // package-private
  <Feature>Repository.java       // package-private, se houver persistência
```

### Checagem automática (ArchUnit)

Mantenha um teste de arquitetura na suíte unitária e acrescente uma regra para cada componente. A dependência é `testImplementation("com.tngtech.archunit:archunit-junit5:<versão atual>")`.

```java
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.classes;
import static com.tngtech.archunit.library.dependencies.SlicesRuleDefinition.slices;

@AnalyzeClasses(packages = "com.example")
class ArchitectureTest {

    @ArchTest
    static final ArchRule noCyclesBetweenComponents =
            slices().matching("com.example.(*)..").should().beFreeOfCycles();

    @ArchTest
    static final ArchRule correlationInternalsAreEncapsulated =
            classes().that().resideInAPackage("com.example.correlation..")
                    .and().resideOutsideOfPackage("com.example.correlation.api..")
                    .should().onlyBeAccessed().byClassesThat()
                    .resideInAPackage("com.example.correlation..");
}
```

## 3. Testes

### Suítes

| Suíte | Diretório | O que testa |
|---|---|---|
| Unit | `src/test/` | Comportamento pelo `api` do componente, sem Spring. Classes internas só quando um algoritmo ou uma regra justificar |
| Integration | `src/test-integration/` | Endpoints, clientes HTTP, banco. Prefira slices (`@WebMvcTest`, `@RestClientTest`…) a `@SpringBootTest` |
| Component | `src/test-component/` | Fluxos completos de um componente (no sentido de arquitetura, não de UI), com as fronteiras reais ou simuladas |
| Shared | `src/test-commons/` | Fixtures e providers reutilizáveis |

Os source sets são configurados no Gradle e ligados à task `check`.

### Nomes e estrutura

- Método: `given<Context>_when<Action>_then<Outcome>`, por exemplo `givenMissingHeader_whenRequestArrives_thenGeneratesCorrelationId`.
- Classe: `<Subject>Test`, `<Subject>IntegrationTest`, `<Subject>ComponentTest`.
- Corpo com blocos `// given`, `// when`, `// then`.

### Regras

- Teste o comportamento pela interface pública, não detalhes internos.
- Mockito só nas fronteiras do componente, com `@ExtendWith(MockitoExtension.class)`.
- Prefira asserts de valor e de comportamento. Use `assertThrows` para erros.
- **Proibido:**
  - `lenient()`;
  - stubs não usados;
  - estado mutável compartilhado entre testes;
  - `assertNotNull` como única verificação;
  - `Thread.sleep` para esperar.
- Evite `ArgumentCaptor`, salvo justificativa.
- Concorrência: testes determinísticos com `CountDownLatch` ou `CyclicBarrier` e timeouts.
- Cubra, quando aplicável: caminho feliz, erros, fallback, fluxo antigo e fluxo novo.
- **Nunca enfraqueça um teste para fazê-lo passar.**

## 4. Erros, logs e segurança

- Sem exceções engolidas. Mensagens de erro sem dados sensíveis.
- Logs sem duplicação e sem tokens, senhas, cookies, `Authorization` ou dados pessoais.
- Sem identificadores de alta cardinalidade como tags de métricas.
- Valide toda entrada externa: tamanho, formato e caracteres de controle.

## 5. Documentação

Atualize `README.md` e `docs/architecture.md` quando a mudança alterar contrato, configuração, fluxo ou componente.
