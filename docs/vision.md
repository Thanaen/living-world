# Vision

## Le but

Brancher le mod sur un monde Minecraft, et que ce monde prenne vie. Quelques personnages y
vivent de façon autonome : ils construisent, voyagent, commercent, se battent et essaient
d'arriver à leurs fins pendant que les joueurs s'occupent des leurs. Savoir qu'ils avancent de
leur côté rend Minecraft moins solitaire.

Un serveur accueille 6 ou 7 NPCs au maximum.

## Les chemins de vie

Chaque NPC suit un chemin de vie. C'est un profil de priorités appliqué à des compétences
communes à tous les NPCs, et un NPC peut en changer.

| Chemin de vie | Ce qu'il fait |
| --- | --- |
| Solitaire | Construit sa maison, cultive un petit champ, élève un troupeau, apprivoise des chiens, s'organise pour vivre à l'abri et en autonomie. Le berger des montagnes. |
| Aventurier | Se déplace sur la carte, monte de petits camps de base, pourfend les monstres, se fabrique un équipement de qualité supérieure. Le sorceleur. |
| Marchand | Accumule des ressources rares (minerais, pièces enchantées, nourriture exotique, potions). Installe son étal dans les villages ou fait la tournée des villages et des camps de joueurs. Quand il ne vend pas, il explore pour s'enrichir, éventuellement escorté par un Aventurier. |
| Bandit | S'installe dans un camp, seul ou à plusieurs. Pille les villages et les joueurs, discrètement et sans violence s'il le peut, par la force sinon. Peut attaquer les Marchands, ou leur revendre son butin. |
| Berger | Gère de grands troupeaux et vend les produits de son élevage. Possède beaucoup de chiens pour sa défense. |
| Bâtisseur | Vit dans les villages et les améliore peu à peu avec des structures qui protègent, embellissent et servent. |
| Médecin | Se constitue un stock de pommes dorées et les vend. |

## Les vies

- Un NPC a trois vies.
- Quand il devrait mourir, il tombe en agonie. S'il reçoit des soins à temps (potion de soin
  ou pomme dorée), il se relève sans perdre de vie. Sinon, il perd une vie et se relève.
- À zéro vie, il meurt définitivement.
- Un NPC regagne une vie en mangeant une pomme dorée alors que sa santé est pleine.

## Les interactions entre personnages

Elles passent toutes par un même mécanisme de contrat (demandeur, prestataire, tâche, paiement).

- Un NPC attaqué peut payer un Bâtisseur pour renforcer son logement.
- Il peut recruter un Aventurier qui vient vivre chez lui un temps et le protège.
- S'il en a les moyens et de la chance, il peut payer des Bandits pour s'en prendre à son
  agresseur, joueur ou NPC.
- Un NPC à qui il reste peu de vies cherche à réunir de quoi payer un Médecin.
- Un Marchand peut engager un Aventurier comme escorte.
- Les villageois vanilla achètent aux Marchands, pour que l'économie tourne même quand aucun
  joueur n'y participe.

## L'intelligence

Le code porte tout ce qui est tactique : se déplacer, construire, combattre, fabriquer. Un
petit LLM bon marché, toujours disponible, prend les décisions de haut niveau et fait parler
les personnages. Les règles précises sont dans la constitution
(`.specify/memory/constitution.md`).

## Feuille de route

Chaque étape laisse le mod jouable et s'appuie sur les précédentes.

1. Un Solitaire qui survit seul : bois, maison, champ, sommeil, défense. Cette étape valide les
   faux joueurs, la navigation et la construction.
2. Les vies et l'agonie.
3. L'Aventurier, qui réutilise le combat et le voyage.
4. Le Marchand et l'économie, villageois vanilla compris.
5. Les contrats entre personnages, puis le Bâtisseur, le Médecin et le Berger.
6. Les Bandits.

## Questions ouvertes

- **Pillage des joueurs absents** : que peut voler un Bandit à un joueur déconnecté, et
  comment le joueur peut-il s'en protéger ou se venger ? À concevoir avant l'étape 6.
- **Construction** : les bâtiments partent de structures pré-dessinées adaptées au terrain.
  Le catalogue de structures et la façon dont un Bâtisseur choisit quoi améliorer restent à
  définir.
- **Réglages des vies** : durée de l'agonie, prix d'une pomme dorée chez le Médecin.
- **Licence** du projet.
