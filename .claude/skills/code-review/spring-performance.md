# Référence — Spring Performance & Best Practices

## Les CRITICAL les plus coûteux en production

---

## 1. Problème N+1 — le tueur silencieux

### Détection
Toute boucle qui appelle un repository → N+1 garanti.

```java
// CRITICAL — N+1 : 1 requête pour findAll() + N requêtes pour getAppointments()
List<Patient> patients = patientRepository.findAll();
for (Patient patient : patients) {
    List<Appointment> appts = appointmentRepository.findByPatientId(patient.getId());
    // → 1 + N requêtes SQL
}
```

### Corrections

**Option 1 — JOIN FETCH dans la requête**
```java
// Dans le repository
@Query("SELECT p FROM Patient p LEFT JOIN FETCH p.appointments WHERE p.status = :status")
List<Patient> findAllWithAppointments(@Param("status") PatientStatus status);
```

**Option 2 — @EntityGraph**
```java
@EntityGraph(attributePaths = {"appointments", "appointments.doctor"})
List<Patient> findByStatus(PatientStatus status);
```

**Option 3 — DTO Projection (le plus performant)**
```java
@Query("""
    SELECT new com.accenture.dto.PatientSummary(p.id, p.fullName, COUNT(a))
    FROM Patient p LEFT JOIN p.appointments a
    WHERE p.status = :status
    GROUP BY p.id, p.fullName
""")
List<PatientSummary> findSummariesByStatus(@Param("status") PatientStatus status);
```

---

## 2. findAll() sans pagination

```java
// CRITICAL — charge toute la table en mémoire
List<Patient> all = patientRepository.findAll();
```

```java
// ✅ Toujours paginer les listes potentiellement grandes
Page<Patient> findAll(Pageable pageable);

// Dans le controller
@GetMapping("/patients")
public Page<PatientResponse> list(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "createdAt") String sort) {
    var pageable = PageRequest.of(page, size, Sort.by(sort).descending());
    return patientService.findAll(pageable).map(PatientResponse::from);
}
```

---

## 3. @Transactional manquant ou mal positionné

```java
// CRITICAL — deux writes sans transaction : incohérence si la 2e échoue
public void transferDossier(UUID fromId, UUID toId) {
    patientRepository.removeFromDoctor(fromId);      // commit immédiat
    patientRepository.assignToDoctor(toId);          // si ça plante → données corrompues
}
```

```java
// ✅
@Transactional
public void transferDossier(UUID fromId, UUID toId) {
    patientRepository.removeFromDoctor(fromId);
    patientRepository.assignToDoctor(toId);
    // Rollback automatique si exception
}
```

### Pièges @Transactional fréquents

```java
// ❌ MAJOR — méthode private : @Transactional ignoré (proxy Spring ne s'applique pas)
@Transactional
private void saveInternal() { ... }

// ❌ MAJOR — self-invocation : contourne le proxy
public void outerMethod() {
    this.innerTransactionalMethod(); // @Transactional ignoré !
}

// ❌ MAJOR — catching RuntimeException sans re-throw → rollback ne se déclenche pas
@Transactional
public void save(Patient p) {
    try {
        repo.save(p);
    } catch (RuntimeException e) {
        log.error("error", e); // avalé → pas de rollback
    }
}
```

---

## 4. FetchType.EAGER non justifié

```java
// MAJOR — charge TOUJOURS les appointments même quand inutile
@OneToMany(fetch = FetchType.EAGER)
private List<Appointment> appointments;
```

```java
// ✅ LAZY par défaut + JOIN FETCH explicite quand nécessaire
@OneToMany(fetch = FetchType.LAZY, mappedBy = "patient")
private List<Appointment> appointments;
```

**Règle** : EAGER = jamais sur `@OneToMany` / `@ManyToMany`. Acceptable sur `@ManyToOne` uniquement si la relation est toujours nécessaire.

---

## 5. Détection N+1 avec spring.jpa.show-sql

Ajouter en dev/test pour auditer les requêtes générées :

```yaml
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        generate_statistics: true
  logging:
    level:
      org.hibernate.stat: DEBUG
      org.hibernate.SQL: DEBUG
```

Ou utiliser **Hypersistence Optimizer** / **datasource-proxy** pour détecter N+1 en CI.

---

## 6. Cache sur données stables

```java
// SUGGESTION — données de référence rarement modifiées
@Cacheable(value = "specialties", key = "#root.methodName")
public List<MedicalSpecialty> findAllSpecialties() {
    return specialtyRepository.findAll();
}

@CacheEvict(value = "specialties", allEntries = true)
public MedicalSpecialty createSpecialty(CreateSpecialtyCommand cmd) { ... }
```

```yaml
# application.yml
spring:
  cache:
    type: caffeine
  caffeine:
    spec: maximumSize=500,expireAfterWrite=300s
```

---

## 7. Projections SQL — éviter SELECT *

```java
// MAJOR — charge tous les champs même si on affiche juste nom + id
List<Patient> patients = patientRepository.findAll();

// ✅ Interface Projection — Spring Data génère le SELECT ciblé
public interface PatientSummaryView {
    UUID getId();
    String getFullName();
    String getNationalId();
}

List<PatientSummaryView> findAllProjectedBy();
```

---

## 8. Spring Boot — configuration production essentielle

```yaml
# application-prod.yml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20          # dimensionner selon le nb de threads
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
  jpa:
    open-in-view: false              # CRITICAL à désactiver — cause N+1 en prod
    properties:
      hibernate:
        jdbc:
          batch_size: 50             # batch inserts/updates
        order_inserts: true
        order_updates: true

server:
  tomcat:
    threads:
      max: 200
      min-spare: 10
```

> `spring.jpa.open-in-view=true` (valeur par défaut !) maintient la session Hibernate ouverte pendant tout le traitement HTTP → cause des N+1 invisibles dans les vues/serialization. **Toujours mettre à `false`.**

---

## Checklist Performance rapide

- [ ] Aucun `findAll()` sans `Pageable` sur une table > 1000 lignes attendues
- [ ] Aucune boucle qui appelle un repository
- [ ] `@Transactional` sur toutes les méthodes multi-writes
- [ ] `FetchType.EAGER` absent sur `@OneToMany` / `@ManyToMany`
- [ ] `spring.jpa.open-in-view=false` en production
- [ ] Pool HikariCP dimensionné explicitement
- [ ] Projections SQL utilisées pour les listes/recherches
