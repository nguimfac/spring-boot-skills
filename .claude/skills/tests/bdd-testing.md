---
name: bdd-testing
description: >
  Architect and generate production-grade unit and integration tests following BDD (Behavior-Driven Development) methodology
  for Java / Spring Boot applications with hexagonal or layered architecture.
  Use this skill whenever the user wants to write tests, structure test suites, generate Gherkin scenarios, implement
  Cucumber step definitions, or review test architecture on a Java/Spring Boot project.
  Trigger on phrases like "écrire des tests", "tester ce service", "BDD", "Gherkin", "Cucumber", "Given/When/Then",
  "test unitaire", "test d'intégration", "couvrir ce cas", "tester ce use case", "@Test", "JUnit", "Mockito",
  "Testcontainers", "@WebMvcTest", "@DataJpaTest", or any request to validate business behavior in a Spring Boot app.
  Always use this skill before generating test code — it enforces structure, naming, layering, and BDD correctness.
---

# BDD Testing Skill

Génère des tests **unitaires** et **d'intégration** de qualité production, structurés selon l'approche BDD.
L'objectif : des tests qui documentent le comportement métier, pas juste la couverture de code.

---

## Philosophie BDD appliquée

> *"Les tests BDD décrivent ce que le système FAIT, pas comment il le fait."*

| Principe | Mauvais | Bon |
|---|---|---|
| Nommage | `testSave()` | `should_persist_patient_when_data_is_valid()` |
| Focus | Tester l'implémentation | Tester le comportement observable |
| Granularité | 1 assert par test | 1 scénario par test (plusieurs asserts cohérents OK) |
| Isolation | Tests couplés | Chaque test est indépendant et auto-suffisant |

---

## Étape 1 — Analyse du contexte

Avant de générer quoi que ce soit, identifier :

1. **Couche à tester** → Domain (unitaire pur) ? Application/Use Case ? Adapter/Infrastructure ? API REST/GraphQL ?
2. **Comportements métier** → Quels cas nominaux, alternatifs, et d'erreur existent ?
3. **Dépendances** → Base de données, services externes, repositories, event bus, clients HTTP ?
4. **Architecture** → Hexagonale (ports & adapters) ? Layered classique ?

→ Toujours lire `bdd-test-framework.md` avant de générer du code de test.

---

## Étape 2 — Cartographie des scénarios BDD

Structurer les scénarios **avant** d'écrire une ligne de code de test.

### Template Gherkin (langage universel)

```gherkin
Feature: <Nom du comportement métier>
  En tant que <acteur>
  Je veux <action>
  Afin de <valeur métier>

  Background:
    Given <état initial commun à tous les scénarios>

  Scenario: <cas nominal — happy path>
    Given <précondition spécifique>
    When  <action déclenchante>
    Then  <résultat attendu observable>
    And   <résultat complémentaire si nécessaire>

  Scenario: <cas alternatif ou limite>
    Given ...
    When  ...
    Then  ...

  Scenario: <cas d'erreur — sad path>
    Given ...
    When  ...
    Then  <erreur ou comportement de rejet attendu>
```

**Règles de qualité des scénarios :**
- Chaque `Scenario` = 1 comportement = 1 raison d'échouer
- Les `Given` décrivent l'état du monde, pas le code
- Les `When` sont des actions utilisateur/système, UNE seule par scénario
- Les `Then` vérifient des effets observables (pas des états internes)
- Nommer les scénarios en langage métier, compréhensible par un non-développeur

---

## Étape 3 — Architecture des tests

### Pyramide de tests (référence de distribution)

```
         [  E2E / Contrat  ]   ← rare, coûteux, lent
        [  Intégration      ]  ← couverture des adapters & flows
       [  Unitaires          ] ← domaine, use cases, règles métier
```

### Organisation des dossiers (Clean Architecture)

```
src/test/
├── unit/
│   ├── domain/          ← entités, value objects, règles métier pures
│   └── application/     ← use cases, services applicatifs (mocks des ports)
├── integration/
│   ├── adapter/
│   │   ├──          ← @WebMvcTest (controllers)
│   │   └──          ← @DataJpaTest (repositories, DB embarquée)
└── fixtures/        ← builders, mothers, helpers partagés
```

### Règles de séparation strictes

| Niveau | Dépendances autorisées | Dépendances interdites |
|---|---|---|
| Unit | Mocks, Stubs, Fakes | Base de données, HTTP, Fichiers |
| Integration | DB embarquée, WireMock | Services externes réels |
| E2E | Environnement complet | Mocks |

---

## Étape 4 — Patterns obligatoires

### Pattern 1 : Arrange / Act / Assert (AAA) — mapping Given/When/Then

```java
// Java exemple
@Test
void should_reject_appointment_when_patient_has_conflict() {
    // GIVEN (Arrange)
    var patient = PatientMother.withActiveAppointment();
    var slot = SlotFixture.overlappingWith(patient.currentAppointment());
    given(appointmentRepository.findConflicts(any())).willReturn(List.of(existing));

    // WHEN (Act)
    var result = useCase.schedule(new ScheduleCommand(patient.id(), slot));

    // THEN (Assert)
    assertThat(result.isFailure()).isTrue();
    assertThat(result.getError()).isInstanceOf(ConflictingAppointmentException.class);
    verify(appointmentRepository, never()).save(any());
}
```

### Pattern 2 : Object Mother / Test Data Builder

Centraliser la création des données de test. Jamais de `new Entity()` inline dans les tests.

```java
// Object Mother
public class PatientMother {
    public static Patient valid() { return Patient.builder()...build(); }
    public static Patient withActiveAppointment() { ... }
    public static Patient minorPatient() { ... }
}

// Builder fluent
public class AppointmentBuilder {
    public static AppointmentBuilder anAppointment() { return new AppointmentBuilder(); }
    public AppointmentBuilder forPatient(Patient p) { this.patient = p; return this; }
    public AppointmentBuilder atSlot(TimeSlot s) { this.slot = s; return this; }
    public Appointment build() { ... }
}
```

### Pattern 3 : Fake vs Mock — choisir intelligemment

| Situation | Outil | Raison |
|---|---|---|
| Repository simple | Fake (HashMap en mémoire) | Rapide, lisible, pas de framework |
| Service complexe avec vérification d'appel | Mock (Mockito/Mocktail) | Vérifier les interactions |
| Service externe HTTP | WireMock / MockWebServer | Simuler les réponses réseau |
| DB réelle nécessaire | Testcontainers / SQLite in-memory | Intégration authentique |

### Pattern 4 : Naming Convention

```
should_<résultat_attendu>_when_<condition>()
given_<contexte>_<action>_<résultat>()   ← alternative acceptable
```

---

## Étape 5 — Génération du code

Après avoir cartographié les scénarios et choisi les patterns :

1. **Générer les fixtures/mothers en premier** → fondation des tests
2. **Générer les tests unitaires** du domaine et des use cases (zero Spring context)
3. **Générer les tests d'intégration** des adapters (persistence, REST)
4. **Générer les step definitions Cucumber** si le projet utilise Cucumber

→ Consulter `bdd-test-framework.md` pour les exemples complets, dépendances Maven, et configuration.

---

## Checklist qualité (à valider avant de livrer les tests)

- [ ] Chaque test a un nom qui décrit un comportement métier
- [ ] Chaque test couvre UN seul scénario (une seule raison d'échouer)
- [ ] Les données de test passent par des Mothers/Builders, pas inline
- [ ] Les mocks ne testent pas l'implémentation (vérifier uniquement les contrats)
- [ ] Les tests unitaires n'ont aucune dépendance I/O
- [ ] Les tests d'intégration utilisent des doubles authentiques (Testcontainers, WireMock)
- [ ] Les cas d'erreur (sad paths) sont couverts autant que les happy paths
- [ ] Les tests sont indépendants et peuvent s'exécuter dans n'importe quel ordre
- [ ] La couverture des branches est > 80% sur le domaine métier
