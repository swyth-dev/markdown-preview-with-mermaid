# Documentation des Flux d'Assiduité - Connecteur Auriga

## Vue d'ensemble

Ce document décrit les flux complets de gestion de l'assiduité dans le connecteur Auriga, incluant :
- La création des interventions
- La création des participations
- La mise à jour des participations (assiduité)

## 1. Création des Interventions

### Contexte

Les interventions sont **créées dans Auriga** (via l'interface utilisateur, un workflow, un import, ou manuellement). Le connecteur ne crée **pas** les interventions, il les **synchronise** depuis Auriga vers Edusign.

### Flux de synchronisation des interventions (Auriga → Edusign)

```mermaid
flowchart TD
    A[Auriga<br/>Source des données] -->|1. GET /api/queryResultExport/queryId<br/>Filtre: 14 jours glissants| B[FavoritesModule<br/>fetchFavoritesData]
    B -->|Parse interventions<br/>Parse étudiants/professeurs<br/>Parse groupes| C[FavoritesModule<br/>parseFavoritesData]
    C -->|Mapping vers format Edusign| D[FavoritesModule<br/>mapToEdusign]
    D -->|2. Envoi des personnes| E[ScheduleSync<br/>sendPersonsToEdusign]
    D -->|3. Envoi des groupes| F[ScheduleSync<br/>sendGroupsToEdusign]
    D -->|4. Envoi des cours| G[ScheduleSync<br/>sendCoursesToEdusign]
    E -->|Upsert étudiants/professeurs| H[Edusign API]
    F -->|Upsert groupes| H
    G -->|Upsert cours/interventions| H
    H -->|Cours créés avec<br/>API_ID = auriga_intervention_ID| I[Edusign<br/>Destination]
    
    style A fill:#e1f5ff
    style I fill:#e8f5e9
    style H fill:#fff3e0
```

### Détails techniques

- **Endpoint utilisé** : `GET /api/queryResultExport/{interventionsDetailFavoriteQueryId}`
- **Filtrage** : La requête favorite est pré-configurée dans Auriga pour filtrer sur 14 jours glissants
- **Format des données** : Les interventions contiennent les étudiants, professeurs, groupes dans des chaînes formatées
- **Mapping API_ID** : Format `auriga_intervention_{ID}` où `{ID}` est l'ID de l'intervention dans Auriga

## 2. Création des Participations

### Contexte

Les participations sont **créées automatiquement dans Auriga** lors de la création d'une intervention avec des participants (étudiants/professeurs). Le connecteur ne crée **pas** les participations, il les **met à jour** avec les données d'assiduité.

### Processus dans Auriga

```mermaid
flowchart LR
    A[Création Intervention<br/>dans Auriga] -->|Avec participants| B[Création automatique<br/>des Participations]
    B -->|Une participation par<br/>étudiant/professeur| C[Participations<br/>dans Auriga]
    
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#e8f5e9
```

## 3. Mise à jour des Participations (Assiduité)

### Flux de synchronisation de l'assiduité (Edusign → Auriga)

```mermaid
flowchart TD
    A[Edusign<br/>Source des données] -->|1. getCoursesReadyForAbsenceSubmission| B[AbsencesSync<br/>syncAbsencesFromEdusign]
    B -->|Pour chaque cours| C{Cours avec<br/>étudiants/professeurs?}
    C -->|Oui| D[Pour chaque étudiant]
    C -->|Oui| E[Pour chaque professeur<br/>si activé]
    D -->|État présent/absent<br/>Motif absence si absent<br/>Durée<br/>Commentaire| F[attendanceMapper]
    E -->|Signature = présent<br/>Pas signature = absent| F
    F -->|Mapping API_ID → ID Auriga<br/>Validation données| G[Construction<br/>AttendanceAuriga]
    G -->|2. PATCH /api/participations?import=true| H[AttendanceService<br/>sendAttendances]
    H -->|Upsert: création ou mise à jour| I[Auriga<br/>Destination]
    I -->|3. Marquer cours comme envoyé| J[setCourseAbsencesSent]
    
    style A fill:#e8f5e9
    style I fill:#e1f5ff
    style F fill:#fff3e0
    style H fill:#fff3e0
```

### Diagramme de décision - Logique d'assiduité

```mermaid
flowchart TD
    Start([Début: Cours prêt<br/>pour envoi assiduité]) --> Loop[Pour chaque<br/>étudiant/professeur]
    Loop --> CheckState{État de<br/>l'étudiant?}
    
    CheckState -->|false<br/>Absent| AbsentPath[absenceId<br/>existe?]
    CheckState -->|true<br/>Présent| PresentPath[attendanceStatus<br/>= PRESENT]
    
    AbsentPath -->|Oui| GetJustified[Récupérer motif<br/>justifié depuis Edusign]
    AbsentPath -->|Non| DefaultUnjustified[Utiliser motif par défaut<br/>non justifié]
    
    GetJustified --> MapReason[Mapper motif Edusign<br/>vers code Auriga]
    DefaultUnjustified --> MapReason
    PresentPath --> SkipReason[absenceReason<br/>= undefined]
    
    MapReason --> Validate{Validation<br/>des données}
    SkipReason --> Validate
    
    Validate -->|Si ABSENT:<br/>absenceReason requis<br/>absenceDuration requis| Valid
    Validate -->|Si PRESENT:<br/>absenceReason optionnel<br/>absenceDuration optionnel| Valid
    
    Valid --> MapIds[Mapping API_ID → ID Auriga<br/>auriga_intervention_123 → 123<br/>auriga_person_456 → 456]
    
    MapIds --> BuildObject[Construction objet AttendanceAuriga<br/>externalCode, person, intervention<br/>attendanceStatus, isRemote<br/>comments, absenceDuration, absenceReason]
    
    BuildObject --> Send[Envoi vers Auriga<br/>PATCH /api/participations?import=true<br/>Upsert: crée si n'existe pas<br/>met à jour si existe]
    
    Send --> End([Fin])
    
    style Start fill:#e1f5ff
    style CheckState fill:#fff3e0
    style Validate fill:#ffebee
    style Send fill:#e8f5e9
    style End fill:#e1f5ff
```

### Structure des données AttendanceAuriga

```typescript
interface AttendanceAuriga {
  externalCode: {
    edusign: string;  // Format: "auriga_intervention_123_auriga_person_456"
  };
  person: {
    id: number;  // ID Auriga (extrait de l'API_ID)
  };
  intervention: {
    id: number;  // ID Auriga (extrait de l'API_ID)
  };
  attendanceStatus: {
    code: "PRESENT" | "ABSENT";
  };
  isRemote: boolean;  // Toujours false actuellement
  comments: {
    fr: string;  // Commentaire optionnel
  };
  absenceDuration?: number;  // En secondes (requis si ABSENT)
  absenceReason?: string;     // Code motif (requis si ABSENT)
}
```

## 4. Flux complet intégré

### Vue d'ensemble du cycle de vie

```mermaid
sequenceDiagram
    participant A as Auriga
    participant C as Connecteur
    participant E as Edusign
    participant U as Utilisateur
    
    Note over A: 1. Création Intervention<br/>(Interface/Workflow/Import)
    A->>A: Création automatique<br/>des Participations
    
    Note over C: 2. Synchronisation Interventions<br/>(2x par jour)
    C->>A: GET /api/queryResultExport/queryId
    A-->>C: Interventions (14 jours glissants)
    C->>E: Upsert Cours/Étudiants/Professeurs
    
    Note over E: 3. Saisie Assiduité<br/>(Interface Edusign)
    U->>E: Marquer présences/absences
    
    Note over C: 4. Synchronisation Assiduité<br/>(Déclenchement)
    C->>E: getCoursesReadyForAbsenceSubmission
    E-->>C: Cours avec assiduité
    C->>C: Mapping vers format Auriga
    C->>A: PATCH /api/participations?import=true
    A-->>C: Confirmation
    C->>E: setCourseAbsencesSent
```

## 5. Endpoints API utilisés

### Récupération des interventions

- **Endpoint** : `GET /api/queryResultExport/{interventionsDetailFavoriteQueryId}`
- **Méthode** : `FavoritesModule.fetchFavoritesData()`
- **Fréquence** : 2 fois par jour
- **Filtre** : 14 jours glissants (configuré dans la requête favorite Auriga)

### Mise à jour des participations

- **Endpoint** : `PATCH /api/participations?import=true`
- **Méthode** : `AttendanceService.sendAttendances()`
- **Fréquence** : Selon déclenchement
- **Comportement** : Upsert (création si n'existe pas, mise à jour si existe)
- **Paramètre `?import=true`** : Indique un import en masse

## 6. Mapping des identifiants

### Format API_ID dans Edusign

- **Intervention** : `auriga_intervention_{ID}` → `intervention.id = {ID}`
- **Personne** : `auriga_person_{ID}` → `person.id = {ID}`
- **Groupe** : `auriga_group_{ID}` → `group.id = {ID}`

### Exemple de mapping

```typescript
// API_ID dans Edusign
const courseApiID = "auriga_intervention_123";
const personApiID = "auriga_person_456";

// Extraction des IDs Auriga
const interventionId = 123;  // Extrait de courseApiID
const personId = 456;         // Extrait de personApiID

// Objet envoyé à Auriga
{
  intervention: { id: 123 },
  person: { id: 456 },
  externalCode: {
    edusign: "auriga_intervention_123_auriga_person_456"
  }
}
```

## 7. Gestion des motifs d'absence

### Configuration requise

```typescript
interface AurigaConfig {
  motifs: Array<{
    type: number;      // Type d'absence dans Edusign
    name: string;      // Code motif dans Auriga
  }>;
  defaultJustifiedAbsenceReason: string;      // Motif par défaut justifié
  defaultUnjustifiedAbsenceReason: string;    // Motif par défaut non justifié
  professorsAttendanceEnabled?: boolean;      // Activer assiduité professeurs
}
```

### Logique de mapping des motifs

```mermaid
flowchart LR
    A[Étudiant absent<br/>dans Edusign] -->|absenceId existe?| B{Justifié?}
    B -->|Oui| C[Récupérer motif<br/>justifié depuis Edusign]
    B -->|Non| D[defaultUnjustifiedAbsenceReason]
    C -->|Mapper type Edusign<br/>vers code Auriga| E[Rechercher dans motifs<br/>configurés]
    E -->|Trouvé| F[Utiliser code Auriga<br/>correspondant]
    E -->|Non trouvé| G[defaultJustifiedAbsenceReason]
    D --> H[Code motif Auriga]
    F --> H
    G --> H
    H --> I[Envoi à Auriga]
    
    style A fill:#e1f5ff
    style H fill:#fff3e0
    style I fill:#e8f5e9
```

## 8. Validation et gestion d'erreurs

### Règles de validation

1. **Si ABSENT** :
   - `absenceReason` est **requis**
   - `absenceDuration` est **requis**
   - Si manquant → Erreur et participation non envoyée

2. **Si PRESENT** :
   - `absenceReason` est **optionnel**
   - `absenceDuration` est **optionnel**

3. **Mapping API_ID** :
   - Format doit être `connectorName_entityName_id`
   - Si format invalide → Erreur et participation non envoyée

### Gestion des erreurs

```mermaid
flowchart TD
    A[Tentative envoi participation] -->|PATCH /api/participations| B{Succès?}
    B -->|Oui| C[Participation mise à jour<br/>dans Auriga]
    B -->|Non| D[Log erreur]
    D -->|Continue avec<br/>suivante| E[Prochaine participation]
    E --> A
    C --> E
    
    style C fill:#e8f5e9
    style D fill:#ffebee
```

## 9. Fréquence de synchronisation

| Type de synchronisation | Méthode | Fréquence | Description |
|------------------------|---------|-----------|-------------|
| **Interventions** | `initialize()` | 2 fois par jour | Synchronisation complète (interventions, personnes, groupes) |
| **Événements** | `syncEvents()` | Toutes les heures | Synchronisation légère (interventions uniquement) |
| **Assiduité** | `sendAbsences()` | Selon déclenchement | Envoi des données d'assiduité vers Auriga |

## 10. Points importants

### ⚠️ À retenir

1. **Les interventions sont créées dans Auriga** (interface/workflow/import). Le connecteur les synchronise vers Edusign.

2. **Les participations sont créées automatiquement** dans Auriga lors de la création d'une intervention avec participants.

3. **Le connecteur met à jour les participations** via `PATCH /api/participations?import=true` (upsert).

4. **Le paramètre `?import=true`** indique un import en masse à Auriga.

5. **Mapping des IDs** : Les API_ID au format `auriga_entityName_ID` sont convertis en ID numérique pour Auriga.

6. **Validation stricte** : Pour les absences, le motif et la durée sont obligatoires.

7. **Gestion des erreurs** : Les erreurs d'envoi sont loggées mais n'interrompent pas le processus pour les autres participations.

## 11. Exemple de flux complet

### Scénario : Un étudiant absent à un cours

```mermaid
sequenceDiagram
    participant A as Auriga
    participant C as Connecteur
    participant E as Edusign
    participant U as Utilisateur
    
    Note over A: Intervention créée<br/>ID: 123
    A->>A: Participation créée<br/>Étudiant ID: 456
    
    C->>A: GET /api/queryResultExport/queryId
    A-->>C: Intervention 123 avec étudiant 456
    C->>E: Upsert cours avec API_ID<br/>auriga_intervention_123
    
    U->>E: Marquer étudiant 456 absent<br/>avec motif justifié type 1
    
    C->>E: getCoursesReadyForAbsenceSubmission
    E-->>C: Cours avec étudiant absent
    C->>E: getJustifiedAbsence(absenceId)
    E-->>C: Motif type 1
    C->>C: Mapper type 1 → code Auriga<br/>depuis config.motifs
    C->>C: Calculer durée<br/>moment(END) - moment(START)
    C->>C: Construire AttendanceAuriga<br/>intervention.id: 123<br/>person.id: 456<br/>status: ABSENT<br/>reason: code_motif<br/>duration: 3600s
    C->>A: PATCH /api/participations?import=true<br/>Upsert participation
    A-->>C: Confirmation
    C->>E: setCourseAbsencesSent
```

## 12. Configuration complète

### Exemple de configuration pour l'assiduité

```typescript
const aurigaConfig: AurigaConfig = {
  // ... autres configs ...
  
  // Configuration requise pour l'assiduité
  motifs: [
    { type: 1, name: "MALADIE" },
    { type: 2, name: "DISPENSE" },
    { type: 3, name: "PERSONNEL" }
  ],
  defaultJustifiedAbsenceReason: "MALADIE",
  defaultUnjustifiedAbsenceReason: "NON_JUSTIFIE",
  professorsAttendanceEnabled: true  // Optionnel
};
```

---

**Document généré pour le connecteur Auriga - Gestion de l'assiduité**
```

Ce fichier markdown contient :
- Des diagrammes Mermaid pour les flux
- Un diagramme de décision pour la logique d'assiduité
- Des séquences pour illustrer les interactions
- La documentation technique complète

Vous pouvez le passer en mode agent ou plan pour le créer dans le projet. Souhaitez-vous que je crée ce fichier maintenant ?
