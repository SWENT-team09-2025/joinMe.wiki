# JoinMe

## Table des matières
1. [Pull Requests (PR)](#pull-requests-pr)
2. [Communication et résolution de conflits](#communication-et-résolution-de-conflits)
3. [Convention de nommage des branches](#convention-de-nommage-des-branches)
4. [Réunions et organisation](#réunions-et-organisation)
5. [Planification des risques](#planification-des-risques)
6. [Fonctionnalités prévues](#fonctionnalités-prévues)

---

## Pull Requests (PR)

### Contenu obligatoire d’une PR
Chaque PR doit inclure :
- **Titre clair et concis** (exemple : `feature/login-authentication`)  
- **Description complète** : problème résolu, solution proposée, référence à l’issue associée  
- **Checklist** :
  - [ ] Tests unitaires/intégration passés  
  - [ ] Respect des conventions de code  
  - [ ] Documentation mise à jour si nécessaire  

### Processus de revue
- Chaque PR doit être revue par **au moins un coéquipier** avant fusion.  
- La revue doit se concentrer sur :
  - **Design** : architecture, patterns, intégration future  
  - **Implémentation** : logique, qualité du code, lisibilité, sécurité  
- **Préfixes pour commentaires** :
  - `important` → problème majeur  
  - `question` → clarification demandée  
  - `nitpick` → détail mineur  

### Règles de fusion
- Fusionner uniquement après :
  - Approbation d’au moins un reviewer  
  - CI/CD verte  
- Pour les PR très petites et triviales, un simple **LGTM** (“Looks Good To Me”) est acceptable.  

---

## Communication et résolution de conflits

### Principes généraux
- **Transparence** : communiquer immédiatement tout conflit ou fusion complexe  
- **Collaboration** : discuter toutes les décisions importantes avant de fusionner  
- **Documentation** : expliquer toute résolution de conflit dans la PR ou le message de commit  

### Canaux de communication
- Canal principal : Telegram / Discord  
- Pour les problèmes urgents ou complexes : réunion rapide vidéo ou physique  
- Documentation : PR GitHub, messages de commit, documentation du code  

### Processus de résolution de conflits
1. Notifier l’équipe dès qu’un conflit est identifié  
2. Analyser ensemble pour déterminer si le conflit est simple ou complexe  
3. Organiser un appel ou mini-réunion pour les conflits complexes  
4. Assigner une personne pour résoudre le conflit et documenter la solution  
5. Fusionner uniquement après validation par tous les membres concernés  

**Bonnes pratiques** :  
- Ne jamais résoudre seul un conflit complexe  
- Garder la discussion centrée sur le code, pas sur l’auteur  

---

## Convention de nommage des branches

### Structure générale
- `type` : type de travail  
- `description` : brève description de la fonctionnalité ou du bug  

### Types de branches
- `feature/` → nouvelle fonctionnalité (ex: `feature/login-authentication`)  
- `bugfix/` → correction de bug (ex: `bugfix/issue-42-navbar`)  
- `hotfix/` → correction urgente en production (ex: `hotfix/payment-error`)  
- `chore/` → tâches techniques (ex: `chore/update-eslint`)  
- `experiment/` → travail exploratoire ou prototype (ex: `experiment/new-dashboard-ui`)  

### Bonnes pratiques
- Utiliser des mots courts et explicites séparés par des `-`  
- Ne jamais créer de branche directement sur `main` ou `master`  
- Chaque branche doit correspondre à une issue ou story du backlog  
- Supprimer les branches locales et distantes après fusion  

---

## Réunions et organisation

### Stand-up régulier
- **Lundi** : 10h00  
- **Jeudi** : 13h00 (lieu défini avant la réunion)  
- **Budget temps** : vérifier les tableaux M1 et M2  

### Organisation SM et PO
| Sprint | Scrum Master | Product Owner |
|--------|--------------|---------------|
| S1     | Vincent      | Saifur        |
| S2     | Jeremy       | Alexis        |
| S3     | Mathieu      | Atilla        |
| S4     | Saifur       | Mathieu       |
| S5     | Atilla       | Bryan         |
| S6     | Alexis       | Saifur        |
| S7     | Vincent      | Jeremy        |
| S8     | Mathieu      | Bryan         |
| S9     | Atilla       | Vincent       |
| S10    | Alexis       | Jeremy        |
| S11    | Jeremy       | Mathieu       |

---

## Planification des risques

### 1. Firebase Integration
- **Risque** : NoSQL, Auth OAuth, règles de sécurité Firestore  
- **Mitigation** : 1-2 membres réalisent tutos Firebase en S1, PoC avant Sprint 1  

### 2. Localisation GPS
- **Risque** : précision GPS, permissions, batterie  
- **Mitigation** : commencer avec localisation basique, optimisations batterie plus tard  

### 3. Notifications push
- **Risque** : policies constructeur Android qui tuent les apps  
- **Mitigation** : centre de notification dans l’app, fonctionnalités avancées en S2+  

### 4. Mode hors-ligne & synchronisation
- **Risque** : conflits d’écriture, résolutions Firestore non adaptées  
- **Mitigation** : mode lecture seule en S1, écritures hors-ligne S2+  

### 5. Google Sign-In OAuth
- **Risque** : multi-étapes de configuration, erreurs cryptiques  
- **Mitigation** : setup S0, documenter, fallback email/mot de passe  

### 6. Google Maps API
- **Risque** : sécurité clé, limite gratuite  
- **Mitigation** : config clé tôt, restrictions package, monitoring usage  

### 7. Limites API & coûts
- **Risque** : dépassement des quotas Firestore ou Maps  
- **Mitigation** : alertes facturation, cache, pagination, limiter utilisateurs  

---

## Fonctionnalités prévues

- Créer un événement  
- Rejoindre un événement  
- Voir événements à proximité  
- Filtrer par catégorie / lieu / date  
- Liste de tous les événements  
- Authentification  
- Chat  
- Carte  
- Profil  
- Notifications pour événements à venir  
- Notifications pour nouvelles catégories suivies  
- Événements récurrents automatiques  
- Événements privés/publics  
- Noter les événements  
- Partager un lien pour les événements  
- Événements sauvegardés / favoris  
- Alertes d’annulation d’événements  
- Signaler un utilisateur  
- Réputation / Note utilisateur  
- Mode sombre / clair  
- Définir le niveau de compétence  
- Lien d’invitation  
- Présence en direct (GPS → notification arrivée)  
- Album photo dans le groupe  
- Heatmap d’événements  
- Synchronisation calendrier  
