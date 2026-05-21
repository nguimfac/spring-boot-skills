---
name: code-review
description: >
  Perform expert-level code review on Java / Spring Boot codebases following industry standards:
  Clean Code (Martin), Effective Java (Bloch), Spring Best Practices, and Hexagonal Architecture (Vernon/Evans).
  Use this skill whenever the user shares code for review, asks for feedback before a MR/PR, wants to validate
  architecture compliance, or says "review ce code", "analyse ce service", "vérifie cette classe", "feedback avant MR",
  "est-ce que ce code est correct", "optimise ça", "qu'est-ce qui ne va pas ici".
  Always use this skill for any code review task — it enforces severity classification, structured reporting,
  line-level annotations, and developer-confirmed corrections. Never eyeball a review without this skill.
---

# Code Review Skill — Java / Spring Boot

Effectue des code reviews de niveau senior/tech lead, structurées, actionnables, et pédagogiques.
Basé sur : **Clean Code** (Martin), **Effective Java** (Bloch), **Spring Best Practices**, **Architecture Hexagonale** (Vernon/Evans).

---

## Workflow obligatoire — 4 phases

```
Phase 1 → Analyse silencieuse du code soumis
Phase 2 → Rapport structuré avec sévérité et localisation
Phase 3 → Validation par le développeur (confirmation avant correction)
Phase 4 → Application des corrections confirmées
```

Ne jamais sauter la Phase 3. Le développeur valide AVANT que le skill corrige quoi que ce soit.

---

## Phase 1 — Analyse silencieuse

Avant d'écrire quoi que ce soit, analyser le code selon les 7 dimensions :

1. **Architecture** → Respect hexagonale/Clean Arch, séparation des couches, dépendances inversées
2. **SOLID & Design Patterns** → SRP, OCP, LSP, ISP, DIP — violations et opportunités
3. **Performance** → N+1, requêtes inutiles, absence de pagination, eager loading non justifié
4. **Métriques de qualité** → Taille fichier/méthode, nb paramètres, complexité cyclomatique, DRY, nommage
5. **Tests** → Couverture des cas métier, qualité des assertions, présence de sad paths
6. **API Design** → Sémantique HTTP, contrats REST/GraphQL, gestion des erreurs
7. **Maintenabilité** → Dead code, couplage, cohésion, lisibilité globale

Consulter les fichiers de référence selon les violations détectées :
- Architecture → `architecture.md`
- Performance / Spring → `spring-performance.md`
- API Design → `pi-design.md`
- Métriques qualité / DRY → `code-metrics.md`

---

## Phase 2 — Rapport structuré

### Format du rapport

```
## 🔍 Code Review — [NomDeLaClasse / NomDuFichier]

### Résumé
| Dimension           | Statut  | Nb issues |
|---------------------|---------|-----------|
| Architecture        | ⚠️ / ✅ | X         |
| SOLID & Patterns    | ⚠️ / ✅ | X         |
| Performance         | ⚠️ / ✅ | X         |
| Métriques qualité   | ⚠️ / ✅ | X         |
| Tests               | ⚠️ / ✅ | X         |
| API Design          | ⚠️ / ✅ | X         |
| Maintenabilité      | ⚠️ / ✅ | X         |

---

### Issues détectées

#### [CR-01] 🔴 CRITICAL — <Titre court>
- **Fichier** : `src/main/java/.../ServiceImpl.java`
- **Ligne(s)** : 42–47
- **Règle violée** : <référence — ex: Effective Java Item 64, SRP, OWASP A03>
- **Problème** :
  ```java
  // Code problématique extrait
  ```
- **Impact** : <conséquence concrète — fuite mémoire, faille sécurité, couplage fort...>
- **Correction suggérée** :
  ```java
  // Code corrigé proposé
  ```
- **Validation** : [ ] Confirmer cette correction

---

#### [CR-02] 🟠 MAJOR — <Titre court>
[même structure]

#### [CR-03] 🟡 MINOR — <Titre court>
[même structure]
```

### Niveaux de sévérité

| Niveau | Emoji | Critère |
|---|---|---|
| CRITICAL | 🔴 | Bloque la MR — bug potentiel, faille sécurité, violation architecturale grave |
| MAJOR | 🟠 | Doit être corrigé avant merge — mauvaise pratique significative, dette technique |
| MINOR | 🟡 | Recommandé — lisibilité, nommage, opportunité de refactoring |
| SUGGESTION | 💡 | Optionnel — amélioration de design, pattern alternatif |

---

## Phase 3 — Validation développeur

Après le rapport, afficher obligatoirement :

```
---
## ✋ Validation requise avant correction

Les corrections suivantes sont prêtes à être appliquées :
- [ ] [CR-01] 🔴 <titre> — ligne(s) XX
- [ ] [CR-02] 🟠 <titre> — ligne(s) XX
- [ ] [CR-03] 🟡 <titre> — ligne(s) XX

**Répondez en indiquant les IDs à corriger** (ex: "Applique CR-01 et CR-02")
ou **"Applique tout"** pour toutes les corrections CRITICAL + MAJOR.
```

Ne pas appliquer une seule correction avant que le développeur ait répondu.

---

## Phase 4 — Application des corrections

Pour chaque correction confirmée :
1. Afficher le diff avant/après clairement
2. Expliquer en 1 phrase pourquoi c'est mieux
3. Si la correction impacte des tests existants, le signaler

```java
// ❌ AVANT [CR-01] — ligne 42
List<Patient> patients = patientRepository.findAll();

// ✅ APRÈS [CR-01]
Page<Patient> patients = patientRepository.findAll(PageRequest.of(page, size));
```

---

## Règles de review par dimension

### Architecture Hexagonale
- Le domaine (entities, value objects) ne doit avoir **aucune dépendance** vers Spring, JPA, ou tout framework
- Les use cases n'importent que des interfaces (ports), jamais des implémentations
- Les adapters (controllers, repositories JPA) ne contiennent **aucune logique métier**
- Les `@Service` applicatifs implémentent une interface port `in`, injectent via interface port `out`
- Toute violation de ces règles = **CRITICAL**

### SOLID
- **SRP** : une classe > 200 lignes ou > 1 responsabilité → MAJOR
- **OCP** : `instanceof` ou `switch` sur un type métier → MAJOR (suggérer polymorphisme/Strategy)
- **DIP** : injection d'une classe concrète au lieu d'une interface → MAJOR
- **ISP** : interface avec méthodes non utilisées par tous ses implémenteurs → MINOR

### Performance
- `findAll()` sans pagination sur une collection potentiellement grande → **CRITICAL**
- Appel repository dans une boucle (N+1) → **CRITICAL**
- `@Transactional` absent sur une méthode multi-écriture → **CRITICAL**
- `FetchType.EAGER` non justifié → MAJOR
- Absence de `@Cacheable` sur des données stables et fréquemment lues → SUGGESTION

### Métriques de qualité (Clean Code + Effective Java)

**Seuils stricts — déclenchement automatique de la sévérité**

| Métrique | Seuil MINOR | Seuil MAJOR | Seuil CRITICAL |
|---|---|---|---|
| Lignes par fichier | > 300 | > 500 | > 800 |
| Lignes par méthode | > 20 | > 40 | > 80 |
| Paramètres par méthode | > 3 | > 5 | > 7 |
| Complexité cyclomatique | > 5 | > 10 | > 15 |
| Niveau d'imbrication (if/for) | > 2 | > 3 | > 4 |
| Duplication (DRY) | bloc > 6 lignes dupliqué | > 2 occurrences | > 3 fichiers |

**Nommage**
- Nommage vague : `data`, `temp`, `result`, `obj`, `list`, `manager`, `helper` → MINOR
- Nommage mensonger : méthode `getX()` qui fait un side effect → MAJOR
- Abréviation non standard : `calcAmt()`, `proc()`, `mgr` → MINOR

**DRY — Don't Repeat Yourself**
- Bloc logique identique dans 2 méthodes → MINOR (extraire méthode privée)
- Bloc identique dans 2 classes → MAJOR (extraire classe utilitaire ou service)
- Constante string/int dupliquée → MINOR (extraire en `static final`)
- Requête JPQL copiée-collée → MAJOR (extraire dans le repository)

**Méthodes**
- Méthode > 20 lignes → MINOR (suggérer extraction)
- Méthode > 40 lignes → MAJOR
- Méthode > 3 paramètres → MINOR (suggérer objet de commande/DTO)
- Méthode > 5 paramètres → MAJOR (Command Object obligatoire)
- Paramètres booléens : `process(data, true, false)` → MAJOR (flag argument = SRP violation)

**Structures de contrôle**
- Imbrication > 2 niveaux → MINOR (early return, extraction méthode)
- Imbrication > 3 niveaux → MAJOR
- `else` après `return` → MINOR (clause de garde)
- Condition négative complexe : `!isNotValid()` → MINOR (inverser la sémantique)

**Autres**
- Retourner `null` au lieu d'`Optional` → MAJOR (Effective Java Item 55)
- Exception générique : `catch (Exception e)` ou `throw new RuntimeException()` → MAJOR
- Magic numbers/strings sans constante : `if (status == 3)` → MINOR
- Commentaires qui expliquent le "comment" au lieu du "pourquoi" → MINOR
- Dead code (méthode/champ jamais appelé) → MINOR (supprimer)
- `TODO` / `FIXME` non trackés → MINOR

### Tests
- Use case sans test unitaire → **CRITICAL**
- Test sans assertion (vide ou juste `assertNotNull`) → MAJOR
- Absence de sad path (seul le happy path couvert) → MAJOR
- Données de test inline (pas d'Object Mother/Builder) → MINOR

### API Design REST
- Verbe HTTP sémantiquement incorrect (POST pour lire, GET pour modifier) → MAJOR
- Pas de code HTTP approprié (200 pour une création au lieu de 201) → MAJOR
- Exposition d'entités JPA directement en réponse (pas de DTO) → **CRITICAL**
- Absence de gestion d'erreur structurée (`@ControllerAdvice`) → MAJOR
- Endpoint non versionné sur une API publique → MINOR
