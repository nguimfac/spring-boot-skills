# Référence — Architecture Hexagonale & SOLID

## Règles d'or de l'architecture hexagonale

### La règle de dépendance (Dependency Rule)
Les dépendances ne pointent **que vers l'intérieur**.
```
[Adapter in] → [Application] → [Domain]
[Adapter out] ← [Application] (via interface port out)
```
Jamais le Domain ne connaît Spring, JPA, ou un framework quelconque.

### Structure de packages canonique

```
com.accenture.project/
├── domain/
│   ├── model/          ← Entités métier, Value Objects (POJO purs)
│   ├── exception/      ← Exceptions métier (pas RuntimeException générique)
│   └── port/
│       ├── in/         ← Interfaces use case (entrée)
│       └── out/        ← Interfaces repository/service externe (sortie)
├── application/
│   └── service/        ← Implémentations des use cases (implémente port.in)
└── adapter/
    ├── in/
    │   └── rest/       ← Controllers REST (appelle port.in)
    └── out/
        └── persistence/ ← Repositories JPA (implémente port.out)
```

---

## Violations CRITICAL les plus fréquentes

### ❌ Dépendance framework dans le domaine
```java
// CRITICAL — Le domaine importe JPA
@Entity
public class Patient {
    @Id @GeneratedValue
    private Long id;
    // → Le domaine est couplé à JPA
}
```
```java
// ✅ Domaine pur — entité JPA séparée dans l'adapter
public class Patient {              // domain/model/Patient.java — POJO pur
    private final PatientId id;
    private final FullName fullName;
}

@Entity @Table(name = "patients")  // adapter/out/persistence/PatientJpaEntity.java
public class PatientJpaEntity { ... }
```

### ❌ Logique métier dans le Controller
```java
// CRITICAL — SRP + violation hexagonale
@PostMapping("/patients")
public ResponseEntity<?> create(@RequestBody PatientRequest req) {
    if (patientRepository.existsByNationalId(req.getNationalId())) {
        throw new ResponseStatusException(HttpStatus.CONFLICT);
    }
    var patient = new Patient(req.getFullName(), req.getNationalId());
    patientRepository.save(patient);
    return ResponseEntity.status(201).body(patient);
}
```
```java
// ✅ Controller délègue au use case
@PostMapping("/patients")
public ResponseEntity<PatientResponse> create(@RequestBody @Valid PatientRequest req) {
    var patient = registerPatient.execute(RegisterPatientCommand.from(req));
    return ResponseEntity.status(HttpStatus.CREATED).body(PatientResponse.from(patient));
}
```

### ❌ Injection d'implémentation concrète (DIP)
```java
// MAJOR — violation DIP
@Service
public class AppointmentService {
    private final PatientJpaRepository patientRepository; // classe concrète
}
```
```java
// ✅ Injection via port (interface)
@Service
public class AppointmentService {
    private final PatientRepository patientRepository; // interface port.out
}
```

### ❌ Entité JPA exposée en réponse REST
```java
// CRITICAL — fuite de la couche persistence + risque sécurité
@GetMapping("/patients/{id}")
public Patient getPatient(@PathVariable Long id) {
    return patientRepository.findById(id).orElseThrow();
    // Expose les annotations JPA, les relations lazy → LazyInitializationException probable
}
```
```java
// ✅ DTO de réponse dédié
@GetMapping("/patients/{id}")
public PatientResponse getPatient(@PathVariable UUID id) {
    return PatientResponse.from(findPatient.execute(new FindPatientQuery(id)));
}
```

---

## Violations SOLID courantes

### SRP — Single Responsibility Principle

**Signal d'alarme** : classe qui fait à la fois validation, transformation, persistance, et notification.

```java
// MAJOR — PatientService fait tout
public class PatientService {
    public void register(PatientRequest req) {
        // 1. Valide
        if (req.getName() == null) throw ...;
        // 2. Transforme
        var entity = new PatientEntity(req.getName(), ...);
        // 3. Persiste
        repo.save(entity);
        // 4. Notifie
        emailService.sendWelcome(req.getEmail());
        // 5. Log métier
        auditService.log("PATIENT_REGISTERED", entity.getId());
    }
}
```
→ Décomposer en `RegisterPatientUseCase`, `PatientValidator`, `NotificationService`.

### OCP — Open/Closed Principle

**Signal d'alarme** : `instanceof` ou `switch` sur un type métier → ajouter un type = modifier la classe.

```java
// MAJOR — violation OCP
public BigDecimal calculateFee(Consultation consultation) {
    if (consultation instanceof GeneralConsultation) return BigDecimal.valueOf(5000);
    if (consultation instanceof SpecialistConsultation) return BigDecimal.valueOf(15000);
    if (consultation instanceof EmergencyConsultation) return BigDecimal.valueOf(25000);
    throw new IllegalArgumentException();
}
```
```java
// ✅ Strategy / polymorphisme
public interface FeeCalculator {
    BigDecimal calculate(Consultation consultation);
}
// Chaque type de consultation porte sa propre règle de calcul
public class GeneralConsultation implements Consultation {
    @Override public BigDecimal fee() { return BigDecimal.valueOf(5000); }
}
```

### DIP — Dependency Inversion Principle

Toute dépendance externe (DB, email, SMS, stockage) doit passer par une interface définie dans le domaine.

```java
// Port défini dans le domaine
public interface NotificationPort {
    void sendWelcome(PatientId patientId, Email email);
}

// Implémentation dans l'adapter (infrastructure)
@Component
public class EmailNotificationAdapter implements NotificationPort {
    @Override
    public void sendWelcome(PatientId patientId, Email email) {
        // logique SMTP / SendGrid
    }
}
```

---

## Value Objects — pratique recommandée (Effective Java Item 17)

Encapsuler les primitives métier dans des Value Objects immutables.

```java
// ❌ Primitive obsession
public class Patient {
    private String nationalId;   // n'importe quelle String passe
    private String email;        // idem
}

// ✅ Value Objects avec validation à la construction
public record NationalId(String value) {
    public NationalId {
        Objects.requireNonNull(value);
        if (!value.matches("^[A-Z]{2}-\\d{6}$"))
            throw new InvalidNationalIdException(value);
    }
}

public record Email(String value) {
    public Email {
        if (!value.contains("@")) throw new InvalidEmailException(value);
    }
}
```

---

## Checklist Architecture rapide

- [ ] Le domaine n'a aucun import `javax.persistence`, `org.springframework`, `jakarta.*`
- [ ] Les use cases injectent uniquement des interfaces (ports out)
- [ ] Les controllers ne contiennent aucune logique conditionnelle métier
- [ ] Les réponses REST utilisent des DTOs dédiés, jamais les entités JPA
- [ ] Chaque use case est couvert par au moins un test unitaire
- [ ] Les exceptions métier héritent d'une classe de base du domaine, pas de `RuntimeException` directement
