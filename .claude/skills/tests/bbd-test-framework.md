# BDD Testing — Java / Spring Boot

## Stack de référence

| Outil | Rôle |
|---|---|
| JUnit 5 | Framework de test principal |
| Mockito | Mocking des dépendances |
| AssertJ | Assertions fluentes et lisibles |
| Cucumber 7+ | Tests BDD avec Gherkin |
| Testcontainers | DB réelle en intégration |
| WireMock | Stubbing HTTP externe |
| Spring Boot Test | Contexte Spring pour intégration |
| ArchUnit | Tests d'architecture |

---

## Dépendances Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-spring</artifactId>
    <version>7.15.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-junit-platform-engine</artifactId>
    <version>7.15.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.wiremock</groupId>
    <artifactId>wiremock-standalone</artifactId>
    <version>3.3.1</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>com.tngtech.archunit</groupId>
    <artifactId>archunit-junit5</artifactId>
    <version>1.2.1</version>
    <scope>test</scope>
</dependency>
```

---

## Structure de projet recommandée

```
src/test/java/com/accenture/project/
├── unit/
│   ├── domain/              ← entités, règles métier pures (zero Spring)
│   └── application/         ← use cases avec mocks des ports
├── integration/
│   ├── adapter/persistence/ ← @DataJpaTest + Testcontainers
│   └── adapter/rest/        ← @WebMvcTest
├── bdd/
│   ├── CucumberRunner.java
│   ├── steps/               ← Step definitions
│   └── config/              ← Spring context BDD
├── architecture/            ← ArchUnit rules
└── fixtures/
    ├── mothers/             ← Object Mothers
    └── builders/            ← Test Data Builders
```

---

## Tests unitaires — Domain / Application Layer

```java
// ZERO annotation Spring — test pur JUnit 5 + Mockito
class RegisterPatientUseCaseTest {

    private final PatientRepository patientRepository = mock(PatientRepository.class);
    private final NotificationPort notificationPort   = mock(NotificationPort.class);
    private final RegisterPatientUseCase sut =
            new RegisterPatientService(patientRepository, notificationPort);

    @Test
    void should_register_patient_when_all_data_is_valid() {
        // GIVEN
        var command = RegisterPatientCommand.builder()
                .fullName("Jean Dupont")
                .dateOfBirth(LocalDate.of(1985, 3, 15))
                .nationalId("NID-001")
                .build();
        given(patientRepository.existsByNationalId("NID-001")).willReturn(false);
        given(patientRepository.save(any())).willAnswer(inv -> inv.getArgument(0));

        // WHEN
        var result = sut.execute(command);

        // THEN
        assertThat(result.getFullName()).isEqualTo("Jean Dupont");
        assertThat(result.getId()).isNotNull();
        verify(notificationPort).sendWelcome(result.getId());
    }

    @Test
    void should_throw_duplicate_exception_when_national_id_already_exists() {
        // GIVEN
        given(patientRepository.existsByNationalId("NID-DUP")).willReturn(true);
        var command = RegisterPatientCommand.builder().nationalId("NID-DUP").build();

        // WHEN / THEN
        assertThatThrownBy(() -> sut.execute(command))
                .isInstanceOf(DuplicatePatientException.class)
                .hasMessageContaining("NID-DUP");

        verify(patientRepository, never()).save(any());
        verifyNoInteractions(notificationPort);
    }
}
```

---

## Tests d'intégration — Persistence Layer

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
@Testcontainers
class PatientJpaRepositoryIT {

    @Container
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16-alpine");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private PatientJpaRepository repository;

    @Test
    void should_persist_and_find_patient_by_national_id() {
        // GIVEN
        var entity = PatientMother.validJpaEntity();

        // WHEN
        repository.save(entity);
        var found = repository.findByNationalId(entity.getNationalId());

        // THEN
        assertThat(found).isPresent();
        assertThat(found.get().getFullName()).isEqualTo(entity.getFullName());
    }

    @Test
    void should_return_empty_when_national_id_not_found() {
        var found = repository.findByNationalId("NONEXISTENT");
        assertThat(found).isEmpty();
    }
}
```

---

## Tests d'intégration — REST Layer

```java
@WebMvcTest(PatientController.class)
class PatientControllerIT {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private RegisterPatientUseCase registerPatientUseCase;

    @Test
    void should_return_201_when_patient_is_successfully_registered() throws Exception {
        // GIVEN
        given(registerPatientUseCase.execute(any()))
                .willReturn(PatientMother.valid());

        // WHEN / THEN
        mockMvc.perform(post("/api/v1/patients")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                            {
                              "fullName": "Marie Curie",
                              "dateOfBirth": "1985-03-15",
                              "nationalId": "NID-001"
                            }
                        """))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").isNotEmpty())
                .andExpect(jsonPath("$.fullName").value("Marie Curie"));
    }

    @Test
    void should_return_409_when_national_id_already_registered() throws Exception {
        // GIVEN
        given(registerPatientUseCase.execute(any()))
                .willThrow(new DuplicatePatientException("NID-001"));

        // WHEN / THEN
        mockMvc.perform(post("/api/v1/patients")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""{ "nationalId": "NID-001" }"""))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.error").value("DUPLICATE_PATIENT"));
    }
}
```

---

## Tests BDD avec Cucumber

### Feature file

```gherkin
# src/test/resources/features/patient-registration.feature
Feature: Enregistrement d'un patient
  En tant que personnel administratif
  Je veux enregistrer un nouveau patient
  Afin de pouvoir gérer ses soins dans le système

  Background:
    Given le système est opérationnel

  Scenario: Enregistrement réussi d'un nouveau patient
    Given aucun patient avec l'identifiant "NID-001" n'est enregistré
    When j'enregistre le patient "Alice Martin" avec l'identifiant "NID-001"
    Then le patient est persisté avec succès
    And une notification de bienvenue est envoyée à "Alice Martin"

  Scenario: Rejet d'un doublon sur l'identifiant national
    Given un patient avec l'identifiant "NID-EXIST" est déjà enregistré
    When j'enregistre un autre patient avec l'identifiant "NID-EXIST"
    Then l'enregistrement est rejeté avec le code erreur "DUPLICATE_PATIENT"
    And aucun nouveau patient n'est persisté en base
```

### CucumberRunner

```java
@Suite
@IncludeEngines("cucumber")
@ConfigurationParameter(key = GLUE_PROPERTY_NAME,
        value = "com.accenture.project.bdd.steps,com.accenture.project.bdd.config")
@ConfigurationParameter(key = FEATURES_PROPERTY_NAME,
        value = "src/test/resources/features")
@ConfigurationParameter(key = PLUGIN_PROPERTY_NAME,
        value = "pretty, html:target/cucumber-reports/report.html, json:target/cucumber-reports/report.json")
public class CucumberRunner {}
```

### Configuration Spring Cucumber

```java
@CucumberContextConfiguration
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
public class CucumberSpringConfig {}
```

### Step Definitions

```java
@Component
public class PatientRegistrationSteps {

    @Autowired
    private RegisterPatientUseCase registerPatientUseCase;

    @Autowired
    private PatientRepository patientRepository;

    private RegisterPatientCommand command;
    private Patient result;
    private Exception thrownException;

    @Given("aucun patient avec l'identifiant {string} n'est enregistré")
    public void no_patient_with_national_id(String nationalId) {
        patientRepository.deleteByNationalId(nationalId);
    }

    @Given("un patient avec l'identifiant {string} est déjà enregistré")
    public void existing_patient_with_national_id(String nationalId) {
        patientRepository.save(PatientMother.withNationalId(nationalId).toEntity());
    }

    @When("j'enregistre le patient {string} avec l'identifiant {string}")
    public void register_patient(String fullName, String nationalId) {
        command = RegisterPatientCommand.builder()
                .fullName(fullName)
                .nationalId(nationalId)
                .build();
        try {
            result = registerPatientUseCase.execute(command);
        } catch (Exception e) {
            thrownException = e;
        }
    }

    @Then("le patient est persisté avec succès")
    public void patient_is_persisted() {
        assertThat(result).isNotNull();
        assertThat(patientRepository.existsByNationalId(result.getNationalId())).isTrue();
    }

    @Then("l'enregistrement est rejeté avec le code erreur {string}")
    public void registration_is_rejected_with_code(String errorCode) {
        assertThat(thrownException).isNotNull();
        assertThat(thrownException).isInstanceOf(DomainException.class);
        assertThat(((DomainException) thrownException).getCode()).isEqualTo(errorCode);
    }

    @Then("aucun nouveau patient n'est persisté en base")
    public void no_patient_persisted() {
        assertThat(patientRepository.count()).isZero();
    }
}
```

---

## Object Mother — Pattern fixture

```java
public class PatientMother {

    public static Patient valid() {
        return Patient.builder()
                .id(UUID.randomUUID())
                .fullName("Jean Dupont")
                .dateOfBirth(LocalDate.of(1985, 3, 15))
                .nationalId("NID-DEFAULT")
                .status(PatientStatus.ACTIVE)
                .build();
    }

    public static Patient withNationalId(String nationalId) {
        return valid().toBuilder().nationalId(nationalId).build();
    }

    public static Patient minorPatient() {
        return valid().toBuilder()
                .dateOfBirth(LocalDate.now().minusYears(15))
                .build();
    }

    public static Patient inactivePatient() {
        return valid().toBuilder().status(PatientStatus.INACTIVE).build();
    }

    public static PatientJpaEntity validJpaEntity() {
        var p = valid();
        var entity = new PatientJpaEntity();
        entity.setId(p.getId());
        entity.setFullName(p.getFullName());
        entity.setNationalId(p.getNationalId());
        return entity;
    }
}
```

---

## Tests d'architecture avec ArchUnit

```java
@AnalyzeClasses(packages = "com.accenture.project")
class CleanArchitectureTest {

    @ArchTest
    static final ArchRule domain_must_not_depend_on_adapters =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("..adapter..", "..infrastructure..");

    @ArchTest
    static final ArchRule application_must_not_depend_on_adapters =
        noClasses().that().resideInAPackage("..application..")
            .should().dependOnClassesThat()
            .resideInAPackage("..adapter..");

    @ArchTest
    static final ArchRule use_cases_must_implement_port =
        classes().that().resideInAPackage("..application.service..")
            .should().implement(JavaClass.Predicates.resideInAPackage("..port.in.."));
}
```

---

## application-test.yml (profil test)

```yaml
spring:
  datasource:
    url: jdbc:tc:postgresql:16-alpine:///testdb  # Testcontainers JDBC URL
    driver-class-name: org.testcontainers.jdbc.ContainerDatabaseDriver
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
  flyway:
    enabled: false  # Désactivé en test, on utilise DDL auto

logging:
  level:
    org.hibernate.SQL: DEBUG
    com.accenture: DEBUG
```