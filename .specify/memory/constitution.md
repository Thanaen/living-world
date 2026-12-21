# Constitution de Living World

Living World est un mod Minecraft qui peuple un serveur de quelques NPCs autonomes. Chacun
poursuit ses propres objectifs pendant que les joueurs vaquent aux leurs. Le concept et la
feuille de route sont décrits dans `docs/vision.md` ; ce document fixe les règles que toute
spécification, tout plan et tout code doivent respecter.

## Principes fondamentaux

### I. Autonomie réelle, monde réellement simulé

- Un NPC DOIT poursuivre ses objectifs sans qu'aucun joueur soit présent ou connecté à proximité.
- Chaque NPC charge lui-même les chunks qui l'entourent. Il n'y a PAS de simulation abstraite
  hors écran : ce qu'un NPC possède ou a construit a été réellement obtenu dans le monde.
- Le budget de conception est de 7 NPCs simultanés par serveur. Toute fonctionnalité DOIT rester
  viable à ce nombre ; au-delà, rien n'est garanti.
- Un NPC PEUT tricher (téléportation de déblocage, raccourci) uniquement quand aucun joueur ne
  peut l'observer. Une triche visible par un joueur est un bug.

Justification : le but du mod est de savoir que d'autres personnages avancent vraiment de leur
côté. Avec si peu de NPCs, le coût du chargement de chunks équivaut à celui d'un petit serveur
fréquenté, et il est accepté.

### II. Côté serveur uniquement, NPCs en « faux joueurs »

- Le mod DOIT fonctionner avec un client Minecraft vanilla, sans rien installer côté joueur.
- Un NPC est un faux joueur : une entité que le serveur traite comme un joueur connecté. Il
  utilise l'inventaire, les outils, la faim, les dégâts et les règles de pose et de casse de
  blocs du jeu, au lieu de les réimplémenter.
- Tout ce qui doit être visible par les joueurs DOIT passer par des mécanismes que le client
  vanilla sait afficher.

Justification : brancher le mod sur un monde doit suffire à lui donner vie.

### III. Le code agit, le LLM décide et parle

- Un LLM est supposé toujours disponible. Le mod n'a PAS de mode de fonctionnement sans LLM.
- Le calibre de référence est un petit modèle de classe « nano ». Toute demande au LLM DOIT
  être conçue pour ce calibre : contexte court, choix fermés parmi des actions proposées par
  le code, sortie structurée validée par un schéma.
- Le LLM intervient sur les grands objectifs, les arbitrages, les négociations et les
  dialogues. Tout ce qui est tactique (déplacement, combat, construction, artisanat) est
  décidé par le code.
- Un appel au LLM NE DOIT JAMAIS bloquer le thread du serveur ni se trouver dans la boucle de
  tick. Les appels sont asynchrones.
- Une réponse du LLM est une proposition : le code la valide avant de l'exécuter. Une réponse
  invalide ou tardive laisse le NPC sur son objectif en cours ; elle ne le fige pas.

Justification : un petit modèle bon marché donne de la personnalité et du jugement, mais il est
lent et faillible à l'échelle d'un tick de jeu.

### IV. Des compétences partagées, pas des classes

- Les capacités des NPCs (récolter, construire, combattre, voyager, élever, commercer…) sont
  des compétences communes, indépendantes du chemin de vie.
- Un chemin de vie (Solitaire, Aventurier, Marchand, Bandit, Berger, Bâtisseur, Médecin) est
  un profil de priorités et d'objectifs appliqué à ces compétences. Il NE DOIT PAS exister de
  hiérarchie de classes par chemin de vie.
- Un NPC DOIT pouvoir changer de chemin de vie sans être recréé.

Justification : les sept chemins de vie réutilisent en grande partie les mêmes capacités ;
les écrire une fois permet d'ajouter un chemin de vie sans dupliquer de code.

### V. Un seul mécanisme de contrat

- Tout service entre deux personnages (protection, construction, soins, escorte, attaque
  commanditée, revente de butin) DOIT passer par le même mécanisme de contrat : un demandeur,
  un prestataire, une tâche, un paiement, une issue.
- Un nouveau type de service s'ajoute comme un nouveau type de tâche, pas comme un nouveau
  système.

Justification : les interactions entre NPCs sont la source de l'impression de monde vivant ;
un mécanisme unique les rend combinables.

### VI. Performance mesurée

- Budget initial : le mod consomme en moyenne au plus 2 ms par tick sur le thread du serveur
  pour l'ensemble des NPCs, hors coût vanilla du chargement de chunks. Ce chiffre est une
  cible de départ, à réviser après les premières mesures.
- Les calculs longs (recherche de chemin, planification) DOIVENT s'exécuter hors du thread du
  serveur, sur des copies immuables des données du monde, ou être découpés sur plusieurs ticks.
- Les chemins critiques NE DOIVENT PAS allouer d'objets à chaque itération.
- Toute optimisation DOIT partir d'une mesure (profilage en jeu, benchmark). Les algorithmes
  critiques ont un benchmark versionné dans le dépôt.
- Le langage est Java. Du code natif (Rust, par l'API Foreign Function & Memory de Java) n'est
  admis que si une mesure montre qu'un point chaud ne tient pas son budget en Java. Pour le
  permettre, les algorithmes critiques travaillent sur des données brutes, derrière une
  interface qui ne dépend pas des classes de Minecraft.

Justification : le mod vit dans la machine virtuelle Java du serveur, et ses données aussi. Un
autre langage impose de copier ces données à la frontière et de livrer un binaire par
plateforme ; ce coût ne se justifie que preuve à l'appui.

### VII. Robustesse et logique testable

- Toute compétence de longue durée DOIT avoir un délai maximal et une issue d'échec explicite.
  Un NPC bloqué DOIT être détecté et débloqué automatiquement.
- L'état d'un NPC (inventaire, vies, objectifs, contrats, mémoire) DOIT survivre à un
  redémarrage du serveur.
- La logique qui ne dépend pas du monde (recherche de chemin sur copie, contrats, économie,
  choix d'objectifs) DOIT être testable sans lancer Minecraft. Les compétences qui agissent
  dans le monde sont couvertes par des tests en jeu automatisés.

Justification : un agent autonome dans un monde ouvert passe l'essentiel de son temps dans des
cas limites ; sans garde-fous ni tests, il finit coincé.

## Contraintes techniques

- **Plateforme** : Minecraft Java Edition avec Fabric (Fabric Loader, Fabric API, Loom, Gradle).
  Une seule version de Minecraft est prise en charge à la fois : la dernière version stable.
  Le premier plan choisit les numéros de version exacts, puis la configuration Gradle du projet
  les fixe ; ils ne sont pas répétés ici.
- **LLM** : le fournisseur, le modèle et la clé sont des réglages du serveur. Aucune clé n'est
  jamais écrite dans le dépôt.
- **Langues** : le code, les identifiants et les messages de commit sont en anglais. Les
  spécifications et la documentation sont en français.

## Méthode de travail

- Le projet suit Spec Kit : chaque fonctionnalité passe par une spécification, un plan et une
  liste de tâches dans `specs/` avant d'être implémentée.
- L'implémentation est réalisée avec Claude Code.
- Chaque plan vérifie sa conformité aux sept principes. Un écart DOIT être justifié par écrit
  dans le plan, ou donner lieu à un amendement de cette constitution.
- Chaque étape de la feuille de route DOIT laisser le mod dans un état jouable.

## Gouvernance

- Cette constitution prévaut sur les spécifications, les plans et les habitudes de code.
- Un amendement se fait par une modification de ce fichier, validée par le mainteneur du
  projet, avec la mise à jour de la version et de la date ci-dessous.
- Versionnement : MAJEUR pour le retrait ou la redéfinition d'un principe, MINEUR pour l'ajout
  d'un principe ou d'une section, CORRECTIF pour une clarification.

**Version**: 1.0.1 | **Ratified**: 2026-12-19 | **Last Amended**: 2026-12-22
