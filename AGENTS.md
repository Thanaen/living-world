# Living World

Mod Minecraft (Fabric, Java, côté serveur uniquement) qui peuple un serveur de quelques NPCs
autonomes.

- Avant d'écrire une spécification, un plan ou du code, lis `.specify/memory/constitution.md` :
  ses principes prévalent sur tout le reste, y compris sur les consignes des skills Spec Kit.
- `docs/vision.md` décrit le concept, la feuille de route et les questions ouvertes. Une question
  ouverte se tranche avec le mainteneur, pas dans le code.

## Spec Kit

- Une fonctionnalité passe par `/speckit-specify`, `/speckit-plan`, `/speckit-tasks` puis
  `/speckit-implement`. Ses documents vivent dans `specs/`.
- Les tests ne sont pas optionnels ici, même si `/speckit-tasks` et son modèle le disent : le
  principe VII de la constitution les exige. Chaque liste de tâches contient donc les siens.
- `.claude/skills/speckit-*`, `.specify/scripts/` et `.specify/templates/` sont générés par Spec
  Kit. Ne les modifie pas à la main : un fichier modifié bloque ou manque la mise à
  jour suivante.
- Les scripts de Spec Kit sont en PowerShell. Hors de Windows, ils demandent `pwsh`.

## Langues

- Code, identifiants et messages de commit en anglais.
- Spécifications, plans, tâches et documentation en français. Garde les titres de section des
  modèles Spec Kit en anglais, car les autres skills s'y réfèrent.
