
## Table of Contents
1. [Pull Requests (PR)](#pull-requests-pr)
2. [Communication and Conflict Resolution](#communication-and-conflict-resolution)
3. [Branch Naming Convention](#branch-naming-convention)
4. [Meetings and Organization](#meetings-and-organization)
5. [Risk Planning](#risk-planning)
6. [Planned Features](#planned-features)
7. [Architecture](#architecture)
8. [Stand up meeting Retrospectives](#stand-up-meeting-retrospectives)
8. [Individual Retrospectives](#individual-retrospectives)

---
## APK downloads
link for M1 APK: https://github.com/SWENT-team09-2025/joinMe/actions/runs/18571156480/artifacts/4292101187

link for M2 APK: https://github.com/SWENT-team09-2025/joinMe/actions/runs/19349836748/artifacts/4563053806

link for M3 APK: https://github.com/SWENT-team09-2025/joinMe/actions/runs/20314040644/artifacts/4903089315

## Pull Requests (PR)

### Required PR Content
Each PR must include:
- **Clear and concise title** (example: `feature/login-authentication`)  
- **Complete description**: problem solved, proposed solution, reference to associated issue  
- **Checklist**:
  - [ ] Unit/integration tests passed  
  - [ ] Code conventions respected  
  - [ ] Documentation updated if necessary  

### Review Process
- Each PR must be reviewed by **at least one teammate** before merging.  
- The review should focus on:
  - **Design**: architecture, patterns, future integration  
  - **Implementation**: logic, code quality, readability, security  
- **Comment prefixes**:
  - `important` → major issue  
  - `question` → clarification needed  
  - `nitpick` → minor detail  

### Merge Rules
- Merge only after:
  - Approval from at least one reviewer  
  - Green CI/CD 
  - SonarCloud line Coverage above or equal to 80%
- For very small and trivial PRs, a simple **LGTM** ("Looks Good To Me") is acceptable.  

---

## Communication and Conflict Resolution

### General Principles
- **Transparency**: immediately communicate any conflict or complex merge  
- **Collaboration**: discuss all important decisions before merging  
- **Documentation**: explain any conflict resolution in the PR or commit message  

### Communication Channels
- Main channel: Telegram / Discord  
- For urgent or complex issues: quick video or in-person meeting  
- Documentation: GitHub PR, commit messages, code documentation  

### Conflict Resolution Process
1. Notify the team as soon as a conflict is identified  
2. Analyze together to determine if the conflict is simple or complex  
3. Organize a call or mini-meeting for complex conflicts  
4. Assign someone to resolve the conflict and document the solution  
5. Merge only after validation by all concerned members  

**Best Practices**:  
- Never resolve a complex conflict alone  
- Keep the discussion focused on the code, not the author  

---

## Branch Naming Convention

### General Structure
- `type`: type of work  
- `description`: brief description of the feature or bug  

### Branch Types
- `feature/` → new feature (ex: `feature/login-authentication`)  
- `bugfix/` → bug fix (ex: `bugfix/issue-42-navbar`)  
- `hotfix/` → urgent production fix (ex: `hotfix/payment-error`)  
- `chore/` → technical tasks (ex: `chore/update-eslint`)  
- `experiment/` → exploratory work or prototype (ex: `experiment/new-dashboard-ui`)  

### Best Practices
- Use short and explicit words separated by `-`  
- Never create a branch directly on `main` or `master`  
- Each branch should correspond to an issue or story from the backlog  
- Delete local and remote branches after merging  

---

## Meetings and Organization

### Regular Stand-up
- **Monday**: 10:00 AM  
- **Thursday**: 1:00 PM (location defined before the meeting)  
- **Time budget**: check M1 and M2 tables  

### SM and PO Organization
| Sprint | Scrum Master | Product Owner |
|--------|--------------|---------------|
| S1     | Vincent      | Saifur        |
| S2     | Jeremy       | Alexis        |
| S3     | Mathieu      | Atilla        |
| S4     | Saifur       | Mathieu       |
| S5     | Atilla       | Bryan         |
| S6     | Alexis       | Saifur        |
| S7     | Vincent      | Jeremy        |
| S8     | Bryan        | Mathieu       |
| S9     | Atilla       | Vincent       |
| S10    | Jeremy       | Bryan         |

---

## Risk Planning

### 1. Firebase Integration
- **Risk**: NoSQL, OAuth Auth, Firestore security rules  
- **Mitigation**: 1-2 members complete Firebase tutorials in S1, PoC before Sprint 1  

### 2. GPS Localization
- **Risk**: GPS accuracy, permissions, battery drain  
- **Mitigation**: start with basic location, battery optimizations later  

### 3. Push Notifications
- **Risk**: Android manufacturer policies that kill apps  
- **Mitigation**: in-app notification center, advanced features in S2+  

### 4. Offline Mode & Synchronization
- **Risk**: write conflicts, Firestore resolutions not adapted  
- **Mitigation**: read-only mode in S1, offline writes in S2+  

### 5. Google Sign-In OAuth
- **Risk**: multi-step configuration, cryptic errors  
- **Mitigation**: setup in S0, document, email/password fallback  

### 6. Google Maps API
- **Risk**: key security, free tier limits  
- **Mitigation**: early key config, package restrictions, usage monitoring  

### 7. API Limits & Costs
- **Risk**: exceeding Firestore or Maps quotas  
- **Mitigation**: billing alerts, caching, pagination, limit users  

---

## Planned Features

- Create an event  
- Join an event  
- View nearby events  
- Filter by category / location / date  
- List of all events  
- Authentication  
- Chat  
- Map  
- Profile  
- Notifications for upcoming events  
- Notifications for new followed categories  
- Automatic recurring events  
- Private/public events  
- Rate events  
- Share a link for events  
- Saved / favorite events  
- Event cancellation alerts  
- Report a user  
- Reputation / User rating  
- Dark / light mode  
- Set skill level  
- Invitation link  
- Live presence (GPS → arrival notification)  
- Photo album in the group  
- Event heatmap  
- Calendar synchronization 

---
## Architecture diagram
### M1
<img width="1001" height="661" alt="archi" src="https://github.com/user-attachments/assets/2973bb48-f006-43f2-8845-b6d91b2c0157" />

### M2
<img width="1197" height="672" alt="Capture d’écran 2025-11-13 à 23 36 03" src="https://github.com/user-attachments/assets/1eda57f0-98d3-428b-b8ea-146c772e79ce" />

### M3
<img width="1230" height="722" alt="Capture d’écran 2025-12-16 à 18 39 24" src="https://github.com/user-attachments/assets/fe22e7a1-07fd-4e3d-91c3-8af84c141abb" />

---
## Stand up meeting Retrospectives
link: https://docs.google.com/spreadsheets/d/1JP2G-xgY9pmDgtnNZiFCyHwZ36dzhrEG2f1E0ikZXrQ/edit?usp=sharing

---
## Team Retrospective
link: https://docs.google.com/spreadsheets/d/1WZ2dqpJOh4WYdSAmrvxXXe0rHtTcU2OUARKQbtBWlHY/edit?usp=sharing

---
## Individual Retrospectives

Mohammed Saifur Rahman: https://docs.google.com/spreadsheets/d/1k04fhzDQo1mQE-oHPIYN_0peLxqp9zTTnMTnieNS174/edit?usp=sharing

Bryan De Matos: https://docs.google.com/spreadsheets/d/10uMKioExqdGLLXqAX2-1xnZwC7TXgH_ZkeewVFqf9Iw/edit?gid=0#gid=0

Pfeffer Mathieu: https://docs.google.com/spreadsheets/d/1lwe0zltGj-_9dWV_mUgRwmvFyXspVsKjqVSjUI9uVrU/edit?usp=sharing

Lonfat Vincent: https://docs.google.com/spreadsheets/d/16i1PSx13N67cyT-iLn0OZwKE1rh_BtuNVnxS84ga0Zc/edit?usp=sharing

Alexis Romain Poudens: https://docs.google.com/spreadsheets/d/1llhirmakY07rtXxNtnxmk8YfAMhN3m6WN9gYDkEQZM8/edit?usp=sharing

Jeremy Zumstein: https://docs.google.com/spreadsheets/d/1bW-qRwDrJUkCFbuC33VTZ9BmrHiM4UxhhqOwBuxIeSM/edit?gid=1953565863#gid=1953565863

Atilla Altug Ulkumen: https://docs.google.com/spreadsheets/d/1xBLEpNVvYF4saDh5hvyWw_y_2UX7hstp_PqZZx8Hl_c/edit?gid=369964006#gid=369964006
