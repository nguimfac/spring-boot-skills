# Référence — Métriques de Qualité, DRY & Clean Code Java

## Tableau de bord des seuils — référence rapide

| Métrique | ✅ OK | 🟡 MINOR | 🟠 MAJOR | 🔴 CRITICAL |
|---|---|---|---|---|
| Lignes par fichier | ≤ 300 | 301–500 | 501–800 | > 800 |
| Lignes par méthode | ≤ 20 | 21–40 | 41–80 | > 80 |
| Paramètres par méthode | ≤ 3 | 4 | 5–6 | ≥ 7 |
| Complexité cyclomatique | ≤ 5 | 6–10 | 11–15 | > 15 |
| Niveaux d'imbrication | ≤ 2 | 3 | 4 | > 4 |
| Duplication (lignes identiques) | 0 | bloc > 6 lignes × 2 | même bloc × 3+ | même bloc dans 3+ fichiers |
| Dépendances par classe (Fan-out) | ≤ 7 | 8–10 | 11–15 | > 15 |

---

## 1. Taille des fichiers et classes

### Fichier > 500 lignes → MAJOR

Un fichier de plus de 500 lignes est presque toujours le signe d'une violation SRP.

```java
// MAJOR — PatientService.java : 650 lignes
// Contient : enregistrement, recherche, mise à jour, archivage,
//            notifications, audit, export PDF, statistiques
// → Décomposer en use cases séparés
```

**Règle de décomposition :**
- 1 classe = 1 responsabilité = 1 raison de changer
- Si vous ne pouvez pas résumer la classe en 1 phrase sans "et" → SRP violé

```
PatientService (650 lignes)
  ↓ Décomposer en :
RegisterPatientUseCase       (~80 lignes)
SearchPatientUseCase         (~60 lignes)
UpdatePatientUseCase         (~70 lignes)
ArchivePatientUseCase        (~50 lignes)
PatientNotificationService   (~90 lignes)
PatientAuditService          (~60 lignes)
```

---

## 2. Taille des méthodes

### Méthode > 20 lignes → MINOR | > 40 lignes → MAJOR

```java
// MAJOR — méthode de 70 lignes, fait tout en un bloc
public void processPatientAdmission(AdmissionRequest request) {
    // 1. Valider (15 lignes)
    if (request.getPatientId() == null) throw ...;
    if (request.getDoctorId() == null) throw ...;
    // ...

    // 2. Charger les entités (10 lignes)
    var patient = patientRepository.findById(...).orElseThrow();
    var doctor = doctorRepository.findById(...).orElseThrow();
    // ...

    // 3. Vérifier disponibilité (12 lignes)
    var slots = scheduleRepository.findAvailableSlots(...);
    // ...

    // 4. Créer l'admission (8 lignes)
    var admission = new Admission(patient, doctor, ...);
    admissionRepository.save(admission);

    // 5. Notifier (10 lignes)
    emailService.sendConfirmation(...);
    smsService.sendAlert(...);
}
```

```java
// ✅ Extraction en méthodes privées focalisées
public void processPatientAdmission(AdmissionRequest request) {
    validateRequest(request);
    var patient = loadPatient(request.getPatientId());
    var doctor  = loadDoctor(request.getDoctorId());
    verifyDoctorAvailability(doctor, request.getSlot());
    var admission = createAdmission(patient, doctor, request);
    notifyStakeholders(admission);
}

private void validateRequest(AdmissionRequest request) { ... }      // ~10 lignes
private Patient loadPatient(UUID id) { ... }                         // ~5 lignes
private void verifyDoctorAvailability(Doctor d, TimeSlot s) { ... } // ~10 lignes
private Admission createAdmission(...) { ... }                       // ~8 lignes
private void notifyStakeholders(Admission a) { ... }                 // ~6 lignes
```

---

## 3. Nombre de paramètres

### > 3 paramètres → MINOR | > 5 → MAJOR | ≥ 7 → CRITICAL

```java
// CRITICAL — 8 paramètres, illisible et fragile
public Appointment createAppointment(
    UUID patientId,
    UUID doctorId,
    LocalDate date,
    LocalTime time,
    String type,
    String notes,
    boolean isUrgent,
    UUID roomId) { ... }

// Appel : createAppointment(id1, id2, date, time, "GENERAL", null, false, roomId)
// → L'ordre des arguments est source d'erreurs silencieuses
```

```java
// ✅ Command Object — Effective Java Item 51
public record CreateAppointmentCommand(
    UUID patientId,
    UUID doctorId,
    LocalDate date,
    LocalTime time,
    AppointmentType type,
    String notes,
    boolean urgent,
    UUID roomId
) {
    // Validation à la construction
    public CreateAppointmentCommand {
        Objects.requireNonNull(patientId, "patientId required");
        Objects.requireNonNull(doctorId,  "doctorId required");
        Objects.requireNonNull(date,      "date required");
        Objects.requireNonNull(time,      "time required");
        Objects.requireNonNull(type,      "type required");
    }
}

// Appel lisible, ordre non critique
public Appointment createAppointment(CreateAppointmentCommand cmd) { ... }
```

### Paramètre booléen (Flag Argument) → MAJOR

```java
// MAJOR — que fait false ici ? Illisible à l'appel
patientService.save(patient, true, false, true);

// ✅ Option 1 : méthodes séparées
patientService.saveAndNotify(patient);
patientService.saveQuietly(patient);

// ✅ Option 2 : Enum expressif
public enum SaveMode { WITH_NOTIFICATION, SILENT, WITH_AUDIT }
patientService.save(patient, SaveMode.WITH_NOTIFICATION);
```

---

## 4. Complexité cyclomatique

La complexité cyclomatique = nombre de chemins d'exécution indépendants.
**Seuil MAJOR : > 10 | CRITICAL : > 15**

Chaque `if`, `else if`, `for`, `while`, `catch`, `&&`, `||`, `case` ajoute +1.

```java
// CRITICAL — complexité ~16
public BigDecimal calculateBill(Patient patient, List<Service> services, boolean isInsured) {
    BigDecimal total = BigDecimal.ZERO;
    for (Service s : services) {                          // +1
        if (s.getType() == ServiceType.CONSULTATION) {   // +1
            if (isInsured) {                              // +1
                if (patient.getInsuranceLevel() == 1) {  // +1
                    total = total.add(s.getPrice().multiply(new BigDecimal("0.1")));
                } else if (patient.getInsuranceLevel() == 2) { // +1
                    total = total.add(s.getPrice().multiply(new BigDecimal("0.2")));
                } else {                                  // +1
                    total = total.add(s.getPrice().multiply(new BigDecimal("0.3")));
                }
            } else {                                      // +1
                total = total.add(s.getPrice());
            }
        } else if (s.getType() == ServiceType.SURGERY) { // +1
            // ... même logique imbriquée
        } else if (s.getType() == ServiceType.LAB) {     // +1
            // ...
        }
    }
    return total;
}
```

```java
// ✅ Strategy Pattern — complexité ramenée à ~2 par classe
public interface BillingStrategy {
    BigDecimal calculate(Service service, Patient patient);
}

@Component
public class InsuredBillingStrategy implements BillingStrategy {
    @Override
    public BigDecimal calculate(Service service, Patient patient) {
        var rate = InsuranceRateTable.rateFor(patient.getInsuranceLevel(), service.getType());
        return service.getPrice().multiply(rate);
    }
}

@Component
public class StandardBillingStrategy implements BillingStrategy {
    @Override
    public BigDecimal calculate(Service service, Patient patient) {
        return service.getPrice();
    }
}

// Use case simplifié
public BigDecimal calculateBill(Patient patient, List<Service> services) {
    var strategy = billingStrategyFactory.forPatient(patient);
    return services.stream()
        .map(s -> strategy.calculate(s, patient))
        .reduce(BigDecimal.ZERO, BigDecimal::add);
}
```

---

## 5. Niveaux d'imbrication

### > 2 niveaux → MINOR | > 3 → MAJOR

```java
// MAJOR — 4 niveaux d'imbrication
public void process(List<Patient> patients) {
    for (Patient patient : patients) {                          // niveau 1
        if (patient.isActive()) {                              // niveau 2
            for (Appointment appt : patient.getAppointments()) { // niveau 3
                if (appt.isPending()) {                        // niveau 4
                    sendReminder(appt);                        // → illisible
                }
            }
        }
    }
}
```

```java
// ✅ Early return + Stream + extraction méthode
public void process(List<Patient> patients) {
    patients.stream()
        .filter(Patient::isActive)
        .flatMap(p -> p.getAppointments().stream())
        .filter(Appointment::isPending)
        .forEach(this::sendReminder);
}
```

**Technique "clause de garde" pour éliminer l'imbrication :**

```java
// ❌ Imbrication inutile
public void admit(Patient patient) {
    if (patient != null) {
        if (patient.isActive()) {
            if (!patient.isAlreadyAdmitted()) {
                doAdmit(patient);
            }
        }
    }
}

// ✅ Early return — code principal au niveau 1
public void admit(Patient patient) {
    if (patient == null) return;
    if (!patient.isActive()) return;
    if (patient.isAlreadyAdmitted()) return;
    doAdmit(patient);
}
```

---

## 6. DRY — Don't Repeat Yourself

### Duplication logique → toujours un MAJOR minimum

#### Cas 1 — Bloc dupliqué dans la même classe

```java
// MAJOR — même logique de validation copiée dans 3 méthodes
public Patient registerPatient(RegisterRequest req) {
    if (req.getNationalId() == null || req.getNationalId().isBlank())
        throw new ValidationException("National ID required");
    if (!req.getNationalId().matches("^[A-Z]{2}-\\d{6}$"))
        throw new ValidationException("Invalid National ID format");
    // ...
}

public Patient updatePatient(UpdateRequest req) {
    if (req.getNationalId() == null || req.getNationalId().isBlank())
        throw new ValidationException("National ID required");        // copié
    if (!req.getNationalId().matches("^[A-Z]{2}-\\d{6}$"))
        throw new ValidationException("Invalid National ID format");  // copié
    // ...
}
```

```java
// ✅ Extraction dans le Value Object — validation à la source
public record NationalId(String value) {
    private static final Pattern FORMAT = Pattern.compile("^[A-Z]{2}-\\d{6}$");
    public NationalId {
        if (value == null || value.isBlank())
            throw new ValidationException("National ID required");
        if (!FORMAT.matcher(value).matches())
            throw new ValidationException("Invalid National ID format: " + value);
    }
}
// Plus jamais de duplication — la règle vit dans le Value Object
```

#### Cas 2 — Requête JPQL dupliquée

```java
// MAJOR — même condition WHERE dupliquée dans 3 méthodes du repository
@Query("SELECT p FROM Patient p WHERE p.status = 'ACTIVE' AND p.doctorId = :id")
List<Patient> findActiveByDoctor(@Param("id") UUID doctorId);

@Query("SELECT COUNT(p) FROM Patient p WHERE p.status = 'ACTIVE' AND p.doctorId = :id")
long countActiveByDoctor(@Param("id") UUID doctorId);

@Query("SELECT p FROM Patient p WHERE p.status = 'ACTIVE' AND p.doctorId = :id AND p.createdAt > :date")
List<Patient> findRecentActiveByDoctor(@Param("id") UUID doctorId, @Param("date") LocalDate date);
```

```java
// ✅ Specifications JPA — composables et DRY
public class PatientSpecs {
    public static Specification<Patient> isActive() {
        return (root, q, cb) -> cb.equal(root.get("status"), PatientStatus.ACTIVE);
    }
    public static Specification<Patient> byDoctor(UUID doctorId) {
        return (root, q, cb) -> cb.equal(root.get("doctorId"), doctorId);
    }
    public static Specification<Patient> createdAfter(LocalDate date) {
        return (root, q, cb) -> cb.greaterThan(root.get("createdAt"), date);
    }
}

// Utilisation composée — DRY et lisible
var spec = where(isActive()).and(byDoctor(doctorId)).and(createdAfter(date));
patientRepository.findAll(spec, pageable);
```

#### Cas 3 — Mapping dupliqué

```java
// MAJOR — même mapping Patient → PatientResponse dans 3 controllers
PatientResponse response = new PatientResponse();
response.setId(patient.getId());
response.setFullName(patient.getFullName());
response.setNationalId(patient.getNationalId());
// ... copié-collé partout
```

```java
// ✅ Factory method dans le DTO — DRY et testable
public record PatientResponse(UUID id, String fullName, String nationalId) {
    public static PatientResponse from(Patient patient) {
        return new PatientResponse(
            patient.getId().value(),
            patient.getFullName().value(),
            patient.getNationalId().value()
        );
    }
}
// Ou MapStruct si mapping complexe
```

---

## 7. Nommage — règles précises

### Variables et champs

| ❌ Interdit | ✅ Correct | Raison |
|---|---|---|
| `data` | `patientRecord` | Trop vague |
| `temp` | `pendingAppointments` | Sans signification |
| `result` | `registeredPatient` | Ambigu |
| `obj` | `targetDoctor` | Non descriptif |
| `list` | `activePatients` | Le type fait partie du nom |
| `mgr` / `svc` | `appointmentService` | Abréviation non standard |
| `flag` | `isUrgentCase` | Booléens : préfixe `is/has/can` |
| `calcAmt()` | `calculateTotalAmount()` | Méthodes : verbe + objet complet |

### Constantes

```java
// MINOR — magic numbers
if (patient.getAge() < 18) { ... }
if (retryCount > 3) { ... }
Thread.sleep(5000);

// ✅ Constantes nommées
private static final int LEGAL_ADULT_AGE   = 18;
private static final int MAX_RETRY_COUNT   = 3;
private static final long RETRY_DELAY_MS   = 5_000L;

if (patient.getAge() < LEGAL_ADULT_AGE) { ... }
if (retryCount > MAX_RETRY_COUNT) { ... }
Thread.sleep(RETRY_DELAY_MS);
```

---

## 8. Dead Code & Maintenabilité

```java
// MINOR — méthode jamais appelée (vérifier avec l'IDE)
private void legacyExportToXml(Patient patient) {
    // TODO: remove after migration — depuis 2022
}

// MINOR — import inutilisé
import java.util.HashMap;  // non utilisé dans la classe

// MINOR — variable assignée mais jamais lue
String debugMessage = "Processing patient " + id;  // jamais loggée

// MAJOR — code commenté au lieu d'être supprimé (le VCS garde l'historique)
// public void oldRegisterMethod(PatientRequest req) {
//     ...150 lignes commentées...
// }
```

---

## Checklist Métriques — scan rapide avant MR

- [ ] Aucun fichier > 500 lignes (hors configuration générée)
- [ ] Aucune méthode > 20 lignes dans le domaine/application
- [ ] Aucune méthode avec > 4 paramètres sans Command Object
- [ ] Aucun paramètre booléen (`boolean flag`) dans les signatures publiques
- [ ] Aucune imbrication > 2 niveaux (early return appliqué)
- [ ] Aucun bloc de > 6 lignes copié-collé 2 fois ou plus
- [ ] Aucune constante numérique/string inline (magic values)
- [ ] Aucun TODO/FIXME non tracké dans un ticket
- [ ] Aucun code commenté laissé en place
- [ ] Complexité cyclomatique ≤ 10 par méthode (vérifiable avec SonarQube)
