# Référence — API Design REST / Spring Boot

## Sémantique HTTP — violations fréquentes

### Verbes HTTP

| Cas d'usage | Correct | Incorrect fréquent |
|---|---|---|
| Créer une ressource | `POST /patients` | `GET /createPatient` |
| Lire une ressource | `GET /patients/{id}` | `POST /getPatient` |
| Remplacement complet | `PUT /patients/{id}` | `POST /updatePatient` |
| Mise à jour partielle | `PATCH /patients/{id}` | `PUT` avec champs optionnels |
| Supprimer | `DELETE /patients/{id}` | `POST /deletePatient` |
| Action métier | `POST /patients/{id}/discharge` | `PUT /dischargePatient?id=X` |

### Codes HTTP

```java
// ❌ MAJOR — 200 pour une création
@PostMapping("/patients")
public ResponseEntity<Patient> create(...) {
    return ResponseEntity.ok(patient); // devrait être 201
}

// ✅
return ResponseEntity.status(HttpStatus.CREATED)
    .header("Location", "/api/v1/patients/" + patient.getId())
    .body(PatientResponse.from(patient));
```

| Situation | Code correct |
|---|---|
| Lecture/Update OK | 200 |
| Création | 201 + header Location |
| Pas de contenu (DELETE) | 204 |
| Mauvaise requête (validation) | 400 |
| Non authentifié | 401 |
| Accès refusé | 403 |
| Ressource introuvable | 404 |
| Conflit (doublon) | 409 |
| Erreur serveur | 500 |

---

## Structure d'erreur standardisée

### ❌ Erreurs non structurées
```java
// MAJOR — stack trace exposée, format inconsistant
throw new ResponseStatusException(HttpStatus.NOT_FOUND, "not found");
// → réponse varie selon le contexte, pas de contrat
```

### ✅ @ControllerAdvice centralisé

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(PatientNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(PatientNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ApiError.of("PATIENT_NOT_FOUND", ex.getMessage()));
    }

    @ExceptionHandler(DuplicatePatientException.class)
    public ResponseEntity<ApiError> handleConflict(DuplicatePatientException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(ApiError.of("DUPLICATE_PATIENT", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex) {
        var fields = ex.getBindingResult().getFieldErrors().stream()
                .map(e -> new FieldError(e.getField(), e.getDefaultMessage()))
                .toList();
        return ResponseEntity.badRequest()
                .body(ApiError.ofValidation("VALIDATION_FAILED", fields));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleUnexpected(Exception ex) {
        log.error("Unexpected error", ex);
        return ResponseEntity.internalServerError()
                .body(ApiError.of("INTERNAL_ERROR", "An unexpected error occurred"));
        // Ne jamais exposer le message d'exception brut en prod
    }
}

// Contrat d'erreur uniforme
public record ApiError(
    String code,
    String message,
    Instant timestamp,
    List<FieldError> fields   // null si pas d'erreur de validation
) {
    public static ApiError of(String code, String message) {
        return new ApiError(code, message, Instant.now(), null);
    }
}
```

---

## DTO — ne jamais exposer les entités JPA

```java
// CRITICAL — entité JPA en réponse directe
@GetMapping("/patients/{id}")
public Patient getPatient(@PathVariable Long id) {  // Patient = entité JPA
    return repo.findById(id).orElseThrow();
    // Risques : LazyInitializationException, exposition de champs sensibles,
    // couplage fort entre API et schéma DB
}
```

```java
// ✅ DTO de réponse avec factory method
public record PatientResponse(
    UUID id,
    String fullName,
    String nationalId,
    LocalDate dateOfBirth,
    String status
) {
    public static PatientResponse from(Patient patient) {
        return new PatientResponse(
            patient.getId().value(),
            patient.getFullName().value(),
            patient.getNationalId().value(),
            patient.getDateOfBirth(),
            patient.getStatus().name()
        );
    }
}
```

---

## Validation des requêtes entrantes

```java
// MAJOR — pas de validation en entrée
@PostMapping("/patients")
public ResponseEntity<?> create(@RequestBody PatientRequest req) {
    // req peut contenir n'importe quoi
}
```

```java
// ✅ Bean Validation + @Valid
public record PatientRequest(
    @NotBlank(message = "Le nom complet est requis")
    @Size(min = 2, max = 100)
    String fullName,

    @NotBlank(message = "L'identifiant national est requis")
    @Pattern(regexp = "^[A-Z]{2}-\\d{6}$", message = "Format invalide (ex: CM-123456)")
    String nationalId,

    @NotNull @Past(message = "La date de naissance doit être dans le passé")
    LocalDate dateOfBirth
) {}

@PostMapping("/patients")
public ResponseEntity<PatientResponse> create(@RequestBody @Valid PatientRequest req) {
    // Si validation échoue → MethodArgumentNotValidException → @ControllerAdvice → 400
}
```

---

## Versioning API

```java
// MINOR — pas de versioning sur API publique/partenaire
@GetMapping("/patients")          // breaking change impossible sans casser les clients

// ✅ Versioning par URL (le plus explicite)
@GetMapping("/api/v1/patients")

// ✅ Versioning par header (plus REST-pur)
@GetMapping(value = "/patients", headers = "X-API-Version=1")
```

---

## Pagination — contrat de réponse

```java
// ✅ Réponse paginée standardisée
public record PagedResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean last
) {
    public static <T> PagedResponse<T> from(Page<T> page) {
        return new PagedResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isLast()
        );
    }
}
```

---

## Idempotence et sécurité

```java
// SUGGESTION — clé d'idempotence pour les POST critiques (évite double-soumission)
@PostMapping("/appointments")
public ResponseEntity<AppointmentResponse> book(
        @RequestHeader("Idempotency-Key") UUID idempotencyKey,
        @RequestBody @Valid BookAppointmentRequest req) {
    // Vérifier si la clé a déjà été traitée → retourner la réponse précédente
    return idempotencyService.executeOnce(idempotencyKey,
            () -> appointmentService.book(req));
}
```

---

## Checklist API Design rapide

- [ ] Verbes HTTP sémantiquement corrects (pas de POST pour lire)
- [ ] Codes de retour appropriés (201 pour création, 204 pour DELETE, etc.)
- [ ] `@ControllerAdvice` présent et couvre les exceptions métier
- [ ] Réponses REST via DTOs dédiés, jamais entités JPA
- [ ] `@Valid` sur tous les `@RequestBody`
- [ ] Pas de stack trace dans les réponses d'erreur en prod
- [ ] Pagination sur tous les endpoints de liste
- [ ] Versioning présent si API consommée par des clients externes
