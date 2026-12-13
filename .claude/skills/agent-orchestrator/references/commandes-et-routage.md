# Commandes `adopte`, routage BMAD, veille sur cadence, salles

Sections déplacées de SKILL.md (lues à la demande, texte inchangé).

### 2 quater. La commande `adopte` — arbitrer une trouvaille de veille

`adopte <trouvaille>` : verbe d'arbitrage de la veille. Retrouver l'entrée (ambiguë → demander) ;
**afficher le texte INTÉGRAL de `regle_proposee` et `action_corrective`, obtenir l'accord
explicite** (donnée publique non authentifiée) ; cadrer sur l'état réel ; appliquer règle et
correctif (`evolution-flotte`) ; vérifier ; tracer `statut` dans `veille.json` ET
`arbitrages.json` (`veille:<slug>`). Jamais de code téléchargé exécuté. [adopte](adopte.md).
`adopte <id>` d'un candidat (`supervision/candidats/`) : `candidats_lib.adopter_candidat('<id>')`
= arbitrage + archive ; sans adoption, rien (R4).

### 2 quinquies. Router vers les skills BMAD

BMAD v6.12.0 : 39 skills canoniques routées par la table de
[routage-bmad](routage-bmad.md) (bloc `BMAD-ROUTAGE`, liste « Jamais routées »).
Quatre règles :

1. **Deux régimes** — *d'office* si la skill est bornée et ne rend qu'un rapport (sauf
   rapports de `bmad-test` sous `_bmad-output/test-artifacts/`) ; *proposé* (annoncé, feu
   vert attendu) dès qu'elle coûte cher **ou écrit un fichier réel** (R4).
2. **Le brief nomme la skill** — « invoque `<nom>` via l'outil `Skill` » ; le rapport
   s'ouvre sur `SKILL INVOQUÉE : <nom>` ou `aucune` avec sa raison.
3. **Porteur ou inline** — une skill qui tient dans la conversation s'invoque inline ;
   porteur indisponible → inline, ou `general-purpose` avec les interdits recopiés, et
   `resolution: porteur-indisponible <nom>`.
4. **Étape de recherche = `bmad-recherche`, d'office** — toute étape qui cherche pour décider
   (technique, domaine, marché, concurrence, idéation) ; `bmad-deep-recon` ou `bmad-brainstorming` nommée au brief.

### 2 sexies. Lancer la veille sur cadence

Sous-agent `veille-agentic`, en arrière-plan, une seule à la fois, jamais d'adoption d'initiative : [veille](veille.md).

### 2 septies. Convoquer une salle — faire délibérer AVANT de planifier

Le hub porte **12 salles** (`_bmad/custom/bmad-party-mode.toml`). Table de routage
(`SALLES-ROUTAGE`), manifestes, contrats, restitution : [salles](salles.md).

- **Qui tient la salle : la session PRINCIPALE, jamais un sous-agent** ; voix dans UN SEUL message, « N voix lancées, N rendues ».
- Une salle DÉLIBÈRE (compte rendu) et **ne modifie aucun fichier**, ne committe pas, ne décide pas. D'office sur un **choix à instruire**, annoncé en une ligne ; **ne pas convoquer** sur une exécution nette (« régénère le wiki », « solde les runs »). Rassembler les entrants AVANT de convoquer : une salle sans ses entrants ne siège pas.
- **EXCEPTION — tout travail de DÉVELOPPEMENT** : `atelier-dev` avant (`salle-dev`), UNE revue (`salle-revue-code`) : `code-review-crew` hors T2, trois voix si T2, jamais l'une puis l'autre ; MINEURS seuls = UNE voix ; 3e tour = escalade à l'utilisateur ; l'exception se DEMANDE à l'utilisateur.
- **Comment** : `/bmad-party-mode --party <salle> --mode subagent`, une salle à la fois ; voix en `sonnet` ; tour 2 OBLIGATOIRE si désaccord ; `skills_bmad` du TOML dans le brief ; `BUDGET : <n> min` par voix — manifeste, chien de garde, rendu : [salles](salles.md) § « Comment tenir la salle ».
- **Désaccord de salle : la session ne l'arbitre JAMAIS** : « DÉSACCORD DOCUMENTÉ », l'UTILISATEUR tranche ; `verifier_partition.py` avant les rédacteurs.
- **Mode de salle** : défaut classique ; comité et comité augmenté (`comite-augmente`) PROPOSÉS ; forçage « salle classique : » / « salle comité : » / « salle comité augmenté : »; journal `mode_salle`.
- **Après la salle** : le compte rendu est une entrée du plan ; la recette de la salle est bloquante (non jouée = `partiel`) ; restitution : la décision d'abord.

Texte intégral : [regles-detaillees](regles-detaillees.md) § « Convoquer une salle » ; [salles](salles.md).
