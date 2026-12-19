# Living World

Un mod Minecraft qui peuple un serveur de quelques NPCs autonomes. Solitaire, Aventurier,
Marchand, Bandit, Berger, Bâtisseur ou Médecin : chacun construit, voyage, commerce et se bat
pour arriver à ses fins, que des joueurs le regardent ou non.

Le projet en est à la conception : il n'y a pas encore de code.

## Les choix de départ

- Mod Fabric côté serveur uniquement : les joueurs gardent un client vanilla.
- Les NPCs sont de faux joueurs qui chargent leurs propres chunks, 7 au maximum par serveur.
- Le code gère l'action (navigation, construction, combat) ; un petit LLM bon marché prend les
  décisions de haut niveau et fait parler les personnages.
- Java, avec un budget de performance mesuré.

## Où lire quoi

- [`docs/vision.md`](docs/vision.md) : le concept, les chemins de vie, la feuille de route et
  les questions ouvertes.
- [`.specify/memory/constitution.md`](.specify/memory/constitution.md) : les principes que
  toute spécification et tout code doivent respecter.

## Méthode

Le projet suit [Spec Kit](https://github.com/github/spec-kit) et est implémenté avec Claude
Code. Chaque fonctionnalité passe par `/speckit-specify`, `/speckit-plan`, `/speckit-tasks`
puis `/speckit-implement`, et ses documents vivent dans `specs/`.
