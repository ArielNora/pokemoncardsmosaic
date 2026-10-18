# Pokémon Mosaic : Spécification

> Document vivant. Mis à jour à chaque précision apportée.
> Statut : **définition en cours**, les technologies ne sont pas encore choisies.
>
> Légende : ✅ confirmé · ❓ **à confirmer** (déduction de ma part) · ⬜ **question ouverte**

---

## 1. Objectif

✅ Assembler des cartes Pokémon en une seule grande image, en plaçant côte à côte les
cartes dont les bords ont les couleurs les plus proches, pour que l'ensemble se lise
comme une image continue.

✅ **Le but final est l'impression d'un poster.** Deux formes possibles :
- un seul grand poster contenant toutes les cartes ;
- deux posters accolés formant un grand poster horizontal.

✅ C'est cette contrainte d'impression qui motivait les essais de formes de grille
(20×14, 31×9…) : il s'agissait de trouver un format imprimable.

✅ Les cartes exclues jusqu'ici (`pikachu.png`) l'étaient **arbitrairement**, juste
pour ajuster le nombre total de cartes à une valeur bien factorisable. Aucun sens
éditorial.

---

## 2. Forme du produit

✅ Un **exécutable avec interface graphique**, organisé en 3 étapes de configuration
suivies d'une vue d'exécution.

### Distribution

✅ **Développé pour un usage personnel d'abord**, mais sans fermer la porte à une
distribution ultérieure. Deux décisions sont prises dès maintenant pour cela :

1. **Framework graphique multiplateforme obligatoire.** C'est le seul vrai point de
   non-retour : changer de framework plus tard signifie réécrire l'interface.
2. **Le dossier de cartes est choisi par l'utilisateur**, jamais codé en dur, dès la
   première version. Sert déjà à l'usage personnel (partage entre machines) et évite
   un rattrapage coûteux touchant l'étape 1, la configuration et la gestion d'erreurs.

Le reste (signature Apple, installateur, icône, polissage des erreurs) relève de
l'empaquetage et reste reportable sans coût.

📌 Note : les visuels de cartes Pokémon appartiennent à The Pokémon Company.
Distribuer l'application ne pose pas de problème, distribuer les images avec, si.
Le point 2 ci-dessus règle la question par construction.

### Langue

✅ **Interface bilingue français / anglais**, avec un sélecteur de langue.

⚠️ À prévoir **dès le départ** : externaliser tous les textes de l'interface. Rajouter
la traduction après coup imposerait de reprendre chaque écran un par un.

---

## 3. Étape 1 : Sélection des cartes

✅ Galerie affichant les cartes avec un aperçu réduit.
✅ L'utilisateur peut **garder ou retirer** chaque carte de l'image finale.
✅ Il peut aussi **retirer un dossier entier** d'un coup.
✅ L'écran affiche les **liens entre cartes** (paires à garder côte à côte).
✅ L'utilisateur peut **créer, modifier et désactiver** des liens depuis l'interface.
✅ Une **liste de liens par défaut** est fournie : ce sont ceux du code actuel
(Solgaleo-Lunala, Entei-Raikou).

✅ Un « lien » signifie : ces cartes restent **adjacentes horizontalement**.

✅ **L'ordre est optionnel, lien par lien.** Chaque lien porte une case « ordre
imposé » : cochée, la séquence saisie est respectée à la lettre (utile quand le sens
a une signification, comme Solgaleo puis Lunala) ; décochée, l'optimiseur peut
retourner le bloc et dispose donc de deux fois plus de placements possibles.

✅ **Les liens vivent dans une bibliothèque séparée**, indépendante des préréglages.
Un préréglage mémorise seulement **lesquels sont actifs**. Rationnel : un lien est un
travail durable (Solgaleo-Lunala restera vrai indéfiniment) alors qu'un préréglage est
un essai de mise en page, jetable. Les mélanger obligerait à ressaisir tous les liens
à chaque nouvelle mise en page.

✅ Un lien peut regrouper **plus de 2 cartes** (trio et au-delà). Le code gère déjà
des blocs de taille quelconque.

📌 **Reportés après la v1** (voir `TODO.md`) : liens verticaux, blocs rectangulaires,
et fixation d'une carte à des coordonnées précises.

✅ **Préréglages nommés** : l'utilisateur enregistre et recharge des configurations
complètes sous un nom (« poster A2 17×17 », « double A3 »). Une configuration couvre
la sélection de cartes, les liens, la grille et les réglages. Permet de comparer
plusieurs mises en page sans tout ressaisir, et de retrouver une config après
l'arrivée d'une nouvelle extension.

⭐ **Tout y est désigné par chemin, jamais par indice.** Les cartes sont numérotées
par leur position dans le dossier trié : l'arrivée d'une extension décale tout ce qui
la suit alphabétiquement. Un préréglage indexé deviendrait alors silencieusement
faux : il retiendrait d'autres cartes, et les liens colleraient des paires que
personne n'a formées. Or c'est **précisément après une nouvelle extension** qu'on
veut retrouver sa configuration. Ce sont les cartes **retirées** qui sont
mémorisées, et non les retenues : une carte arrivée depuis est ainsi incluse
d'office.

✅ Un préréglage nomme les liens **actifs** ; la bibliothèque détient les liens. Il
porte tout de même de quoi **recréer** un lien disparu de la bibliothèque, ordre
libre ou imposé compris : le recréer aux valeurs par défaut changerait la contrainte
donnée à l'optimiseur sans le dire.

✅ Le fichier est du **JSON**, assumé modifiable à la main. Les formulaires écrêtent
donc ce qu'ils reçoivent et **renvoient à la session la valeur retenue**, sans quoi
un champ afficherait une valeur pendant qu'une autre serait calculée. Emplacement :
`QStandardPaths.AppConfigLocation` : Qt sait déjà le dire, et ajouter `platformdirs`
pour cela seul alourdirait un socle tenu à trois dépendances.

---

## 4. Étape 2 : Grille et format d'impression

✅ Choix de la **taille de l'image finale**, avec des **presets de formats
d'impression** (A4, A5, et d'autres formats plus grands ou plus petits).
✅ Choix de la **taille des cartes** et des **dimensions de la grille**, les deux
ajustables.
✅ **Aperçu des pages** : montre la disposition et les proportions du résultat,
feuille, marges, coupes et cases vides, avec les illustrations dès qu'un
agencement est choisi. Il a remplacé le fil de fer d'origine le 2026-09-20.

### Grandeur maître

✅ **Le format d'impression commande.** L'utilisateur choisit un format (A2, A3…) et
des dimensions de grille ; la **taille des cartes en pixels se calcule** pour remplir
la feuille au DPI voulu. On part du papier, puisque la finalité est l'impression.

✅ **Résolution d'impression : 300 DPI par défaut, modifiable au moment de
l'export, avec alerte au plafond.**

Les cartes sources faisant 734 px de large, il existe un DPI au-delà duquel l'app
interpole sans ajouter de détail. L'app calcule ce plafond pour le format choisi et
prévient l'utilisateur s'il le dépasse, dans le dialogue d'export, à côté du
nombre de mégapixels que la valeur choisie donne.

| Format | Carte imprimée (grille 17×17) | DPI max utile | Image à 300 DPI |
|---|---|---|---|
| A3 | 17,5 mm | 1065 | 17 Mpx |
| A2 | 24,7 mm | 755 | 35 Mpx |
| A1 | 34,9 mm | 534 | 70 Mpx |
| A0 | 49,5 mm | **377** | 139 Mpx |

300 DPI passe donc partout, y compris en A0, mais avec peu de marge sur ce dernier.

### Grilles compatibles avec les formats d'impression

📐 Les cartes font **0,717** de rapport largeur/hauteur (734 × 1024), les formats de la
série A font **0,707**. Une grille **carrée en nombre de cartes** a donc exactement le
rapport d'une carte, soit **1,37 % d'écart** avec le papier, quelle que soit sa
taille. Les grilles allongées essayées jusqu'ici (20×14, 31×9) en sont très loin.

⚠️ Les tableaux de grilles ci-dessous raisonnent encore sur **281 cartes**, le jeu
d'origine. Le jeu compte désormais **441 cartes**, et 21×21 = 441 les place
exactement, sans une case vide. À reprendre.

**Cas A : un seul poster, feuille portrait.** Grille carrée N×N, écart 2,47 %.

| Grille | Cartes | Écart vs 281 |
|---|---|---|
| 16×16 | 256 | −25 |
| 17×17 | 289 | +8 |
| 18×18 | 324 | +43 |

Bande blanche résiduelle correspondante, si l'image occupe toute la largeur :

| Format | Image | Blanc total | Par côté |
|---|---|---|---|
| A3 | 297×410 mm | 10,1 mm | 5,1 mm |
| A2 | 420×580 mm | 14,4 mm | 7,2 mm |
| A1 | 594×820 mm | 21,2 mm | 10,6 mm |
| A0 | 841×1161 mm | 28,3 mm | 14,2 mm |

**Cas B1 : deux feuilles portrait collées.** Chaque moitié devant remplir sa feuille,
elle doit être carrée : la grille est donc forcément 2R×R, écart 2,47 %.

| Grille | Cartes | Écart vs 281 | Coupe |
|---|---|---|---|
| 22×11 | 242 | −39 | 2 × 11×11 |
| 24×12 | 288 | +7 | 2 × 12×12 |
| 26×13 | 338 | +57 | 2 × 13×13 |

**Cas B2 : une seule feuille paysage, sans coupe.** Meilleur ajustement possible, mais
un nombre impair de colonnes interdit la coupe en deux.

| Grille | Cartes | Écart vs 281 | Écart format |
|---|---|---|---|
| 23×12 | 276 | −5 | 1,80 % |
| 25×13 | 325 | +44 | 1,47 % |
| 27×14 | 378 | +97 | 1,19 % |

⚠️ `23×12 = 276` tombe à 5 cartes près du stock actuel et ajuste mieux le format, mais
ses 23 colonnes interdisent la coupe nette. Pour une coupe propre, c'est `24×12 = 288`
(+7 cartes) ; pour un poster simple, `17×17 = 289` (+8 cartes).

### Découpage en plusieurs posters

✅ **Vraie fonction d'export** : l'utilisateur choisit un découpage en N panneaux, et
l'app produit **un fichier par panneau**, chacun au format d'impression choisi.

✅ **La coupe tombe toujours sur un bord de carte**, jamais au milieu. Quand le
découpage est activé, l'app ne propose donc que les grilles dont le nombre de colonnes
est divisible par N.
✅ **Chevauchement réglable** entre panneaux, pour rattraper les imprécisions au
collage.
✅ **Repères de coupe** discrets en bord de panneau, pour faciliter l'alignement.

### Cases vides

✅ **Les cases vides sont autorisées.** C'est ce qui libère définitivement du problème
de factorisation : n'importe quelle grille devient choisissable.

✅ **Avertissements** aux étapes 2 ou 3 : si le nombre de cartes ne tombe pas juste,
l'app indique **combien de cartes ajouter ou retirer** pour atteindre un compte qui
remplit la grille ; sinon elle prévient explicitement qu'il y aura des cases vides.

✅ **Placement manuel des cases vides** : l'utilisateur clique sur la grille d'aperçu
pour désigner l'emplacement de chaque case vide, jusqu'à les avoir toutes placées.

✅ **Les cases vides sont figées** : elles ne bougent jamais, quel que soit le nombre
d'époques, et se retrouvent au même endroit sur l'image finale.

⚠️ **Conséquence sur l'algorithme** : il faut un mécanisme de cases verrouillées que
l'optimiseur ne peut ni déplacer ni remplir. Bonne nouvelle : ce mécanisme existe
déjà sous le nom de `locked_mask` dans `experiments/soft_adjacency_penalty.py`, qui
verrouille des positions fixes. À récupérer plutôt qu'à réinventer.

✅ **La couleur des cases vides est réglable** (étape 3, réglages de base).

✅ **Placement automatique par défaut** : les cases vides sont réparties régulièrement
sur la grille. L'utilisateur peut ensuite les déplacer une par une s'il le souhaite,
le placement manuel reste possible mais n'est jamais obligatoire.

### Reste à définir

✅ **Marge automatique** pour absorber l'écart de 2,47 % : les cartes gardent leurs
proportions exactes et l'image est centrée sur la feuille, laissant une fine bordure
(7 mm par côté sur A2, 10 mm sur A1). Ni déformation ni rognage.
📌 **Reporté après la v1** : laisser l'utilisateur décider quoi faire de cette marge
(couleur au choix, ou autre traitement). Consigné dans `TODO.md`.

✅ **Cartes collées bord à bord, sans marge entre elles**, pour cette version. C'est ce qui donne
l'effet de continuité le plus fort.
📌 **Reporté après la v1** : marges de page et espacement entre cartes réglables.
Consigné dans `TODO.md`, à traiter une fois tout le reste terminé.

---

## 5. Étape 3 : Paramètres de l'algorithme

✅ Nombre d'étapes de l'algorithme.
✅ Fréquence de rafraîchissement de l'aperçu (par défaut toutes les 10 époques,
réglable ici).

✅ **Les quatre seuils sont retenus** :
- **Arrêt sur score atteint** : stopper dès que le score global passe sous une valeur.
- **Arrêt sur stagnation** : stopper si rien ne s'améliore depuis N époques.
- **Tolérance d'acceptation** : écart minimum pour retenir un échange, ou tolérance
  pour accepter un échange légèrement moins bon afin de sortir des minima locaux.
- **Budget de temps** : plafond en minutes.

⚠️ La *tolérance d'acceptation* dans son sens « accepter un peu moins bon » change la
nature de l'algorithme : ce n'est plus une descente stricte mais un recuit simulé.
C'est précisément ce qu'il faut pour dépasser le plateau mesuré ci-dessous.

✅ **Les réglages sont répartis en « de base » et « avancés »**, les choix les plus
techniques étant rangés dans les avancés.

✅ Réglages retenus, en plus des étapes et des seuils : épaisseur des bandes de bord,
métrique améliorée, choix de l'algorithme, résolution d'impression, couleur des
cases vides.

❓ Répartition proposée, **à confirmer ou corriger** :

| De base | Avancés |
|---|---|
| Nombre d'époques | Choix de l'algorithme (descente stricte / recuit simulé) |
| Cadence de rafraîchissement de l'aperçu | Épaisseur des bandes de bord (`strip_size`) |
| Arrêt sur stagnation | Tolérance d'acceptation |
| Budget de temps | Arrêt sur score atteint |
| Couleur des cases vides | |

Principe retenu : en **base**, ce qui se décide par intention (combien de temps, à
quelle fréquence, quelle couleur) ; en **avancés**, ce qui exige de comprendre le
fonctionnement interne (température de recuit, épaisseur de bande, seuil exprimé dans
une échelle de score qui n'a de sens qu'en relatif).

### Principe d'aperçu des réglages

✅ **Chaque réglage dont l'effet est montrable doit être accompagné d'un aperçu en
temps réel**, sur le modèle de l'aperçu de format à l'étape 2. Les réglages purement
techniques (température, seuils d'arrêt) en sont dispensés : leur effet n'est pas
visualisable.

Trois niveaux, selon ce que le réglage permet de montrer :

| Niveau | Réglages | Ce que voit l'utilisateur |
|---|---|---|
| **Aperçu visuel** | Format, grille, découpage, chevauchement, repères de coupe | L'aperçu des pages |
| | **Épaisseur des bandes de bord** | Les bandes surlignées sur une carte, **plus** une petite grille d'essai réoptimisée en direct |
| | Couleur des cases vides | L'aperçu des pages, colorié |
| | DPI | Netteté réelle à la taille imprimée |
| **Projection chiffrée** | Nombre d'époques | Durée estimée et % du gain attendu |
| | Cadence de rafraîchissement | Nombre de clichés qui en résultera |
| **Aucun aperçu** | Température, tolérance, seuils d'arrêt, budget de temps | rien à montrer |

✅ L'**épaisseur des bandes de bord reste en avancé**, mais gagne un aperçu direct.

📐 **Faisabilité vérifiée.** Changer l'épaisseur impose de recalculer les signatures
des 280 cartes : 387 ms à 3557 ms en pleine résolution, donc trop lent pour un
curseur. Sur des copies réduites à 25 %, c'est **25 à 211 ms**, avec une erreur
moyenne inférieure à **0,3 niveau de couleur sur 255** (0,1 %), négligeable, car
réduire une image est déjà un moyennage. Une petite grille d'essai (20 cartes,
1000 itérations) se réoptimise en **37 ms**.

✅ La **résolution d'impression est à l'étape 2**, pas ici : c'est elle qui convertit
le format en taille de cartes en pixels, affichée sur ce même écran. La placer à
l'étape 3 ferait dépendre l'affichage de l'étape 2 d'un réglage situé sur un écran
pas encore vu.

### Comportement mesuré de l'algorithme

Mesuré sur les 280 cartes, grille 20×14, descente stricte, 300 000 itérations :

| Itérations | Score | % du gain total | Échanges retenus | Taux d'acceptation |
|---|---|---|---|---|
| 1 000 | 44 485 | **30,2 %** | 190 | 19,0 % |
| 5 000 | 35 568 | 44,2 % | 365 | 7,3 % |
| 25 000 | 28 823 | 54,8 % | 562 | 2,3 % |
| 100 000 | 25 277 | 60,3 % | 712 | 0,7 % |
| 300 000 | 23 584 | 63,0 % | 822 | **0,3 %** |

Débit : **~24 000 itérations/s**. Score initial 63 727.

Trois enseignements structurants pour l'interface :

1. **Presque tout se joue au début.** 30 % du gain total est acquis en 1 000
   itérations, soit **moins d'un dixième de seconde**. Le reste du calcul grappille.
2. **Le taux d'acceptation s'effondre** de 19 % à 0,3 %. Sur 300 000 tentatives,
   seules **822** aboutissent à un échange.
3. **Conséquence directe sur la timeline** : espacer les snapshots à intervalle
   d'itérations régulier concentrerait la quasi-totalité de la timeline sur une
   période où plus rien ne bouge visuellement.

✅ **Le choix de l'algorithme est exposé** (réglages avancés) : descente stricte ou
recuit simulé. Le plateau mesuré à 63 % confirme que la descente stricte se bloque
dans un minimum local, et que le recuit simulé a un intérêt réel ici.

---

## 6. Vue d'exécution

✅ L'image s'affiche et l'algorithme démarre.
✅ Toutes les N époques, l'aperçu est **mis à jour** avec l'état courant.
✅ Une **timeline en bas de l'image** permet de naviguer d'avant en arrière entre
tous les états enregistrés, **pendant que l'algorithme continue de tourner**.
✅ Les états sont stockés **sous forme de grille d'indices, pas de PNG**, pour
économiser la place. L'image est reconstruite à la demande, en résolution réduite
mais suffisante pour reconnaître les cartes.
✅ À la fin, l'utilisateur **choisit quel état exporter** ; les autres sont jetés.
C'est le cliché **affiché** que le bouton exporte, la timeline servant à le choisir.
Le dialogue ne propose que ce qui relève de l'écriture du fichier, format, pleine
résolution ou vignettes, chevauchement, repères de coupe, et rappelle sans le
rendre modifiable ce qui vient de l'étape 2. L'export tourne en fond, avec
progression par panneau et annulation : 7,3 s mesurées pour un A3 en deux panneaux
à 300 DPI, soit bien assez pour figer la fenêtre.

✅ **Prolonger** poursuit le calcul depuis le dernier cliché en conservant toute
la timeline : les compteurs d'itérations, d'échanges retenus et de temps repartent
de là où ils s'étaient arrêtés. **Repartir d'un cliché** relance depuis l'état
affiché et **abandonne les clichés suivants**, qui ne descendent plus de l'état
courant. Les deux commandes s'éteignent dès que la sélection, les liens ou la
grille changent : les cartes retenues étant renumérotées de 0 à n-1, les mêmes
indices désigneraient d'autres cartes sans que rien ne le signale.

✅ **Navigation au clavier** : flèches gauche et droite pour reculer et avancer
d'un cliché, Origine et Fin pour les extrémités.

✅ **Zoom sur l'aperçu.** Par défaut l'image tient **entière** dans le cadre, haut
et bas compris : l'ajustement se calcule sur les deux dimensions, borner la seule
largeur laissait un poster en portrait dépasser. Les touches `+` et `−`,
Ctrl+molette et les boutons zooment jusqu'à la résolution des vignettes, jamais
au-delà : agrandir davantage n'ajouterait aucun détail. Le **zoom appartient à
l'écran, pas au cliché** : parcourir la timeline le conserve, ce qui permet de
comparer deux états au même endroit du poster. Le rendu du zoom passe par la même
cadence bornée que le reste, une rafale de molette produisant des dizaines de
crans par seconde pour un rendu qui coûte 55 ms.

### Coût de stockage : distinguer la grille de son rendu

⚠️ Le raisonnement « un snapshot ne pèse rien » n'est vrai **que pour la grille**, pas
pour l'image correspondante :

| Ce qu'on stocke | Par snapshot | Pour 800 snapshots |
|---|---|---|
| Grille d'indices | 1,1 Ko | **1,1 Mo**, négligeable |
| Aperçu rendu à 10 % (A1) | 2,0 Mo | **1,6 Go**, impossible |
| Aperçu rendu à 15 % (A1) | 4,5 Mo | **3,5 Go**, impossible |

✅ **Conserver toutes les grilles sans jamais purger.**
✅ **Ne pas mettre les aperçus en cache** : reconstruire l'image à la demande lors de
la navigation, avec un cache limité aux quelques derniers snapshots consultés.

✅ **Contrainte de fluidité levée par la mesure.** Reconstruire un aperçu 17×17 à
partir de vignettes prend **1,5 à 5,3 ms**, très en deçà du budget de 16 ms d'une
image à 60 images/s. Le défilement de la timeline sera fluide.

### Décision d'architecture : travailler sur des vignettes

⭐ **Les images pleine résolution ne servent qu'à l'export.** Tout le reste,
signatures, score, optimisation, aperçus, timeline, se contente de copies réduites
à 25 % (178×246).

| | Pleine résolution | Vignettes à 25 % |
|---|---|---|
| Mémoire pour 280 cartes | **562 Mo** | **35 Mo** |
| Recalcul des signatures (strip 0,1) | 713 ms | 46 ms |
| Reconstruction d'un aperçu 17×17 | impossible | 5,3 ms |

Justification : les signatures ne sont que des moyennes de larges bandes, et l'erreur
introduite par la réduction est inférieure à 0,3 niveau de couleur sur 255. À l'export
seulement, les cartes d'origine sont relues depuis le disque.

Cette seule décision divise l'empreinte mémoire par **16** et rend simultanément
possibles l'aperçu temps réel des réglages et le défilement fluide de la timeline.

✅ **Export en pleine résolution** d'impression : réassemblage à partir des cartes
d'origine, alors que la timeline n'affiche que des aperçus légers.
✅ **Option d'export de la version aperçu** en plus : l'image pleine résolution étant
très lourde, une version légère est bien plus commode dès qu'on ne veut pas imprimer.

✅ **Cadence des snapshots : par échanges retenus.** 1 époque = N échanges
effectivement acceptés, et non N tentatives. Sur le run mesuré (822 échanges pour
300 000 tentatives), cela donne ~82 snapshots bien répartis du début à la fin,
chacun montrant un changement réellement visible.

✅ **Contrôle complet de l'exécution**, les quatre commandes sont retenues :
- **Arrêter définitivement** : la timeline reste consultable, l'export reste possible.
- **Mettre en pause et reprendre** : pour examiner la timeline tranquillement.
- **Repartir d'un snapshot choisi** : relancer depuis un état antérieur en jetant les
  suivants. Particulièrement utile avec un recuit simulé.
- **Prolonger après la fin** : demander des étapes supplémentaires sans recommencer.

✅ **Snapshots temporaires** : ils vivent le temps de la session et sont jetés à la
fermeture, cohérent avec « l'utilisateur choisit l'image à garder, les autres sont
jetées ».

✅ **Formats d'export : PNG, JPEG (qualité réglable) et PDF.** Le PDF porte les
dimensions physiques et le DPI, ce qui lève toute ambiguïté chez l'imprimeur ; le
JPEG reste bien plus léger que le PNG à cette taille.

---

## 7. Points hérités à traiter

Repris du diagnostic du code existant, ils deviennent structurants pour l'app :

- La forme de grille actuelle dépend de la factorisation première du nombre de cartes
  (281 cartes ⇒ bande 281×1). L'étape 2 rend la grille explicite, ce qui **supprime
  ce problème**, mais impose de décider quoi faire des cases vides.
- La transparence des cartes RGBA est aujourd'hui ignorée silencieusement.
- Le stockage partagé des ~350 Mo d'images entre plusieurs machines reste à définir
  (voir `TODO.md`).

---

## 8. Technologies

### Couche graphique : PySide6 (Qt)

✅ Le **cœur de calcul reste en Python** : il fonctionne, il est mesuré, et les
décisions d'architecture tiennent dans quelques centaines de lignes de numpy.

✅ **PySide6** pour l'interface. Chaque besoin de la spec correspond à un composant
éprouvé :

| Besoin | Composant |
|---|---|
| Galerie de 280 vignettes sélectionnables | `QListView` en mode icônes (virtualisé) |
| Grille en fil de fer, cliquable | `QGraphicsView` |
| Image live + curseur de timeline | `QGraphicsView` + `QSlider`, via signaux |
| Calcul en fond, pause/stop/reprise | `QThread` + signaux |
| Bilingue FR/EN | `tr()` + Qt Linguist, **intégré au framework** |
| Empaquetage macOS + Windows | PyInstaller |

Argument décisif : l'internationalisation est une exigence dure, et Qt est le seul
candidat à la fournir nativement plutôt que via une bibliothèque tierce à câbler.

### Dépendances : numpy + Pillow uniquement

✅ **opencv et scipy sortent de l'application.** Mesuré sur l'environnement actuel :

| Paquet | Poids | Sort ? |
|---|---|---|
| opencv | 99 Mo | ✂️ Pillow fait ouvrir / redimensionner / écrire |
| scipy | 75 Mo | ✂️ `cdist` remplacé par 2 matrices précalculées |
| scikit-learn | 32 Mo | ✂️ dépendance optionnelle des seules `experiments/` |
| numpy | 24 Mo | conservé |
| Pillow | 13 Mo | conservé |

**245 Mo aujourd'hui, dont 206 Mo inutiles à l'application.** Socle de calcul ramené
à 37 Mo : une différence sensible sur un exécutable distribuable.

Vérifié : une matrice de distances en numpy pur est **bit à bit identique** à celle de
scipy (écart max 0,00).

### Bibliothèques d'appoint

- **img2pdf** : export PDF : intègre le JPEG sans recompression et fixe la taille de
  page en millimètres. Exactement ce qu'attend un imprimeur.
- ~~platformdirs~~ : écarté le 2026-08-20 : `QStandardPaths` de Qt donne le même
  emplacement sans quatrième dépendance.
- **JSON** pour la persistance : lisible, modifiable à la main, comparable dans git.
- **pytest** : tests.

⚠️ Réserve : un export A0 fait 139 Mpx, soit 418 Mo en mémoire. Si ça coince,
**pyvips** traite les très grandes images en flux, mais il ajoute une dépendance
native qui complique l'empaquetage. À ne sortir qu'en cas de besoin avéré.

### Optimisation du cœur : matrices de distances précalculées

⭐ Deux matrices 280×280 (droite↔gauche et bas↔haut) remplacent tous les appels à
`cdist`. Mesuré :

| | Débit | Coût |
|---|---|---|
| Via `cdist` (actuel) | 473 000 coutures/s | aucun |
| Via matrices précalculées | **10 084 000 coutures/s** | 1,2 Mo, 4 ms de précalcul |

**Gain ×21.** C'est ce qui rend le recuit simulé praticable, puisqu'il demande
beaucoup plus d'itérations que la descente stricte.

✅ **À intégrer avant l'interface**, pour que l'UI se branche sur une base stable.

## 9. Avancement

État au 2026-08-29. À tenir à jour : c'est ce document qui fait foi si la
conversation est perdue.

### Fait

**Cœur de calcul** : chargement en vignettes, matrices de distances précalculées,
liens à ordre optionnel, cases vides figées, recuit simulé, seuils d'arrêt,
timeline de clichés, export poster en PNG/JPEG/PDF avec découpage en panneaux.

**Interface** : une barre de préréglages, puis les trois écrans :
1. Sélection des cartes : galerie, filtrage par dossier, chargement progressif,
   bibliothèque de liens (créer, modifier, activer, liens par défaut)
2. Paramètres : les pages, la famille « Grille » (presets d'impression, aperçu fil
   de fer, cases vides cliquables) et la famille « Algorithme » (recherche et
   paramètres avancés, avec aperçus et projections chiffrées)
3. Vue d'exécution : image live, timeline navigable au clavier, zoom,
   lancer/pause/arrêter, prolonger, repartir d'un cliché, export du cliché
   affiché

**Outillage** : hook `pre-commit` (ruff + pytest fichier par fichier), interface bilingue FR/EN,
962 tests. Interface auditée en entier, en deux lots, `ui/` d'abord, puis la vue
d'exécution, la mise en page, les réglages et l'export.

### Les deux derniers chantiers de la v1, faits

| Sujet | État |
|---|---|
| **Empaquetage** | ✅ `.app` macOS autonome, 118 Mo, construit par `paquet/construire.sh`. ⚠️ Non signé valablement : démarre sur vos machines, refusé par Gatekeeper ailleurs. Voir `paquet/README.md`. |
| **Images des cartes** | ✅ **441/441**, illustrations nues 734×1024 en WebP q80 (56,4 Mo). Miroir public dans un dépôt dédié, récupération anonyme depuis l'application elle-même. Voir `docs/IMAGES.md`. |

## 10. Journal des décisions

| Date | Décision |
|---|---|
| 2026-08-16 | Objectif poster confirmé ; forme exécutable + UI en 3 étapes actée ; définition avant technologies |
| 2026-08-16 | Étape 2 : le format d'impression est la grandeur maître, la taille des cartes en découle |
| 2026-08-16 | Export multi-panneaux retenu comme vraie fonction (N fichiers) |
| 2026-08-16 | Cases vides autorisées, placées manuellement par l'utilisateur, et **figées** pendant toute l'optimisation |
| 2026-08-16 | Liens créables et modifiables par l'utilisateur, avec une liste par défaut reprise du code actuel |
| 2026-08-16 | Les 4 seuils retenus ; export pleine résolution **et** version aperçu |
| 2026-08-16 | Cadence des snapshots par **échanges retenus**, pas par tentatives |
| 2026-08-16 | Contrôle d'exécution complet : stop, pause/reprise, reprise depuis un snapshot, prolongation |
| 2026-08-16 | Cartes collées sans marge en v1 ; liens verticaux, blocs rectangulaires et cartes à coordonnées fixes reportés après v1 |
| 2026-08-16 | Marge automatique pour absorber l'écart de format (ni déformation ni rognage) |
| 2026-08-16 | Snapshots temporaires ; export PNG + JPEG + PDF |
| 2026-08-16 | Usage personnel d'abord, mais framework multiplateforme et dossier de cartes configurable **dès le départ** |
| 2026-08-16 | Préréglages nommés pour la configuration complète |
| 2026-08-16 | Découpage sur bords de cartes, avec chevauchement réglable et repères de coupe |
| 2026-08-16 | Réglages séparés en « de base » et « avancés » |
| 2026-08-16 | Interface bilingue FR/EN, à prévoir dès le départ |
| 2026-08-16 | Cases vides réparties automatiquement par défaut, ajustables à la main |
| 2026-08-16 | Ordre d'un lien **optionnel, lien par lien** (case « ordre imposé ») |
| 2026-08-16 | Liens dans une **bibliothèque séparée** ; un préréglage ne mémorise que les liens actifs |
| 2026-08-16 | DPI à 300 par défaut, modifiable, avec alerte au plafond utile ; placé à l'étape 2 |
| 2026-08-16 | Grilles conservées sans purge, mais **aperçus reconstruits à la demande** (pas de cache complet) |
| 2026-08-16 | Répartition base/avancés validée ; l'épaisseur des bandes reste en avancé mais gagne un aperçu |
| 2026-08-16 | **Principe général : tout réglage dont l'effet est montrable reçoit un aperçu temps réel** |
| 2026-08-16 | **Architecture : travail sur vignettes à 25 %**, pleine résolution réservée à l'export (562 Mo → 35 Mo) |
| 2026-08-16 | **PySide6 (Qt)** retenu pour l'interface, l'i18n native emporte la décision |
| 2026-08-16 | **opencv et scipy sortent** de l'application : socle ramené à numpy + Pillow (245 Mo → 37 Mo) |
| 2026-08-16 | **Matrices de distances précalculées** (gain ×21), à intégrer **avant** l'interface |
| 2026-08-20 | Liens composés dans un **dialogue à deux listes** (cartes disponibles / séquence) : une case à cocher n'a pas de rang, une ligne de liste en a un |
| 2026-08-20 | Les traductions Qt (`qtbase`) sont chargées **aussi en français** : sans elles un dialogue affiche « Cancel » en pleine interface française |
| 2026-08-20 | Aperçu d'exécution : ajustement sur les **deux** dimensions, zoom plafonné à la résolution des vignettes, et zoom conservé d'un cliché à l'autre |
| 2026-08-20 | L'export porte sur le **cliché affiché** ; format, orientation, DPI et panneaux restent à l'étape 2, seules les décisions d'écriture sont dans le dialogue |
| 2026-08-20 | Chaque panneau est **écrit avant que le suivant ne soit rendu**, et un export annulé efface ses fichiers partiels |
| 2026-08-20 | Préréglages **désignés par chemin** et non par indice, pour survivre à l'arrivée d'une extension ; ce sont les cartes **retirées** qui sont mémorisées |
| 2026-08-20 | `platformdirs` écarté : `QStandardPaths` suffit, le socle reste à trois dépendances |
| 2026-08-20 | Les formulaires **renvoient à la session** la valeur qu'ils ont écrêtée, un préréglage étant modifiable à la main |
| 2026-08-24 | **La récupération automatique est abandonnée.** Trois cents lignes ont été bâties sur des images jamais regardées, qui se sont révélées encadrées et non nues ; une autre voie refusait 438 requêtes sur 438. Les illustrations sont désormais **déposées à la main**, et le projet n'interroge plus aucun site |
| 2026-08-29 | **Pas de certificat de signature, sur aucun système.** Un certificat OV, le moins cher, ne supprime pas l'avertissement Windows tant que la signature n'a pas de réputation ; seul un EV le fait, bien plus cher. Pour un outil personnel, deux clics expliqués dans le README règlent mieux le problème. Écarte la distribution à des inconnus, où l'avertissement ferait abandonner |
| 2026-08-29 | **Le dossier de sortie n'est plus deviné une fois empaquetée.** `~/Pictures` n'existe qu'en anglais ; la ligne de commande réclame désormais `--output-dir` plutôt que de créer un dossier à côté du bon |
| 2026-08-29 | **L'application quitte le style natif pour Fusion**, et pose elle-même ses deux palettes Qt. Mesuré : le style macOS dessine exactement les mêmes pixels qu'une souris soit dessus ou non, 0 sur 3600, parce que macOS n'a pas de convention de survol pour les boutons ; Fusion en change 3307. Le renoncement au rendu natif est assumé : l'application vise aussi Windows et Linux, et Fusion lui donne la même apparence sur les trois. Les palettes sont les nôtres parce que changer de style remplace celle du système, ce qui ferait perdre le mode sombre |
| 2026-08-29 | **L'étape 2 se parcourt par onglets**, à la manière d'une création de personnage : la liste des parties à gauche, le détail à droite, une coche verte quand la partie est réglée et un avertissement sinon. Un seul formulaire portait tout, dimensions, format, orientation, finesse, panneaux, cases vides, sans dire par quoi commencer. Une partie est **prête** quand l'utilisateur l'a validée par « Suivant » **et** que son contenu tient toujours debout : revenir en arrière ne défait rien, mais casser un réglage rallume l'avertissement. « Suivant » reste **unique** : il déroule les parties avant de changer d'étape, deux boutons du même nom à l'écran ne disant pas lequel quitte l'étape |
| 2026-08-29 | **Onglet 1 : les seules dimensions de la grille.** Pas un mot du format d'impression, qui se décide à l'onglet suivant : le mêler obligeait à tout arbitrer d'un coup. Deux champs, cinq propositions, la grille en grand, et une ligne d'état d'une seule couleur, rouge des cartes ne tiennent pas, jaune il reste des vides à placer, vert c'est prêt. On ne passe qu'au vert |
| 2026-08-29 | **Les cases vides ne se placent plus d'office.** L'application en répartissait une d'office, quitte à la remplacer : la grille s'ouvrait déjà trouée, à des endroits que personne n'avait choisis, et rien ne disait qu'on pouvait les déplacer. C'est désormais un geste, que l'étape 2 compte et réclame. La répartition régulière reste offerte sur un bouton, qui **achève** un placement commencé sans défaire ce qui a été posé |
| 2026-09-12 | **La finesse utile se mesure sur la carte réelle**, écart et largeur imposée compris, et non sur la feuille divisée par les colonnes. Précise la décision du 2026-09-06 : la finesse d'impression part de ce maximum. Mesuré par l'audit sur A2, grille 21×21 : 932 DPI annoncés avec ou sans écart, alors qu'avec 5 mm d'écart la carte de 599 px en supporte 1225. La finesse proposée d'office était donc trop basse dès qu'on écartait les cartes, et l'export avertissait à tort au-delà. ⚠️ **À l'écran, la carte se mesure à une finesse fixe, 1200**, et non à celle de la session : sa largeur en pixels dépend de la finesse par ses arrondis, et un maximum qui bougerait avec la finesse qu'il sert à régler ferait osciller l'onglet « Résolution ». L'export, dont la finesse est arrêtée, mesure à la sienne |
| 2026-09-12 | **La mise à jour du catalogue ne défait pas le travail en cours.** Elle rechargeait le dossier dans tous les cas, et un chargement repart d'une session vide : les exclusions posées carte par carte et les liens composés à la main disparaissaient, même quand rien n'était arrivé. Reproduit : trois cartes exclues et un lien, puis « Mettre à jour le catalogue » sur un dossier complet, et plus rien. Désormais, une mise à jour du dossier courant qui n'apporte rien ne recharge pas. Si des cartes arrivent, exclusions et liens, **désactivés compris**, sont figés par leur **chemin** avant le rechargement et reposés après : les indices se décalent dès qu'une carte arrive, et un préréglage ne garde que les liens actifs. Les cartes nouvelles sont retenues ; un réglage visant une carte disparue est écarté et dit. La grille proposée à l'étape 2, elle, se repropose : un nouveau nombre de cartes rouvre la question, comme au premier chargement |
| 2026-09-12 | ⚠️ **À l'export, la forme vient de l'agencement affiché**, et non de la grille de l'étape 2. Décidé par l'utilisateur. Colonnes, lignes et cases vides se lisent dans la grille gardée. L'aperçu, lui, dessinait la forme de la session : un agencement 3×3 gardé, puis une grille passée en 2×2 à l'étape 2, s'affichait en quatre cases, une vraie carte peinte en case vide, et l'alerte de débordement comme la place des feuilles se calculaient sur une autre grille, alors que le fichier écrit suivait bien l'agencement. L'étape 2 n'est pas touchée. Écarte : recaler l'étape 2 sur l'agencement ouvert, qui aurait changé ce qu'on retrouve en revenant en arrière et remis les feuilles à zéro ; bloquer l'export tant que les formes diffèrent |
| 2026-09-13 | **L'aperçu d'export se peint morceau par morceau, comme le fichier.** Sur plusieurs feuilles, il traitait la mosaïque d'un seul bloc : la couleur d'écart couvrait le papier entre deux morceaux, la bordure caméléon cernait le poster entier au lieu de chaque morceau, et ses quatre coins restaient au fond. Cochée seule, la bordure sautait en outre l'aplat d'écart. Reproduit par l'audit contre `render_panel`. L'aperçu groupe désormais les cases par feuille, peint l'aplat puis le caméléon par-dessus, et mélange les coins du pixel d'angle vers le fond, comme l'export. ⚠️ **La bordure de chaque morceau est rognée à sa feuille** : quand deux morceaux se touchent à la coupe, celle de l'un repeignait de taches claires les écarts de l'autre, vu sur une capture et non par les tests. Sur le papier, elle tombe au-delà du bord et ne s'imprime pas |
| 2026-09-13 | **Le multi-lancement, second onglet de l'étape d'exécution.** Demandé et précisé par l'utilisateur, fait. À la fin, chaque groupe porte son rang, son meilleur score et, s'il a été arrêté, « interrompu » ; ses cinq vignettes se cliquent, le cliché choisi s'affiche en grand, zoomable, et le meilleur de tous est choisi d'office. « Garder » le met dans une case et dans la bibliothèque, « Enregistrer dans la bibliothèque » l'écrit sans prendre de case. Une case venue du multi-lancement, cliquée, le retrouve dans son groupe. **Les flèches parcourent les groupes** (demandé le 2026-09-13) : gauche et droite dans le groupe, haut et bas d'un groupe à l'autre au même rang, ramené au dernier cliché d'un groupe plus court. **La fin du multi-lancement dit que plus le score est bas, plus l'agencement est optimisé**, juste après le nombre de lancements terminés : le score se lit à l'envers d'une note. ⚠️ **En recuit, les cinq derniers clichés ne sont pas toujours les cinq meilleurs** : la timeline prend aussi des échanges qui dégradent. On garde bien les cinq derniers, comme décidé, mais le titre affiche le plus petit score du groupe, et non celui du dernier. ⚠️ **Les vignettes des groupes se composent petites** : à pleine taille, cent mosaïques de 441 cartes prenaient 10 s d'interface figée, contre 0,06 s en ne gardant qu'un pixel sur 26 de chaque vignette. ⚠️ **Un seul calcul à la fois d'un onglet à l'autre** : lancer, prolonger ou repartir d'un cliché est refusé et grisé pendant un multi-lancement, et réciproquement. L'utilisateur choisit combien de lancements enchaîner, **20 au plus**. Ils tournent **l'un après l'autre**, jamais en parallèle (machine juste en mémoire), **avec les mêmes réglages** : le tirage aléatoire des échanges suffit à les différencier, et des groupes aux mêmes réglages se comparent. De chaque lancement, on garde **les 5 derniers clichés de sa timeline**, qui en sont aussi les 5 meilleurs, chaque cliché étant une amélioration. Pendant le calcul, **l'image du lancement en cours** et une progression globale (« lancement 3 sur 10 »). À la fin, les agencements sont **présentés par groupe, un par lancement**, et se choisissent comme au lancement simple. **Les 4 cases gardées restent la limite** pour aller à l'export ; chaque agencement peut en plus s'enregistrer dans la **bibliothèque des agencements**, sans limite. **Chaque lancement dure comme un lancement simple**, selon les réglages d'arrêt de l'étape 2, et l'onglet annonce la durée totale estimée. **Arrêté en cours de route**, le multi-lancement présente les groupes déjà finis **et** celui qui tournait, avec les clichés qu'il avait : rien de calculé n'est perdu. Les résultats **restent disponibles tant que l'application est ouverte**, même en changeant d'étape, jusqu'au multi-lancement suivant ; fermer l'application perd ceux qui ne sont pas enregistrés. Écarte : faire varier les réglages d'office ou par lancement, garder 5 clichés étalés ou le seul meilleur, relever la limite des cases, montrer les groupes au fil de l'eau, une barre de progression sans image, un temps total à répartir, jeter le lancement interrompu ou tout abandonner, écrire les résultats sur le disque |
| 2026-09-13 | **Partir d'un agencement enregistré dès le début.** Décidé par l'utilisateur, **pas encore implémenté, compréhension en cours de confirmation**. Un bouton « Tous les agencements… » rejoint la **barre du haut**, à côté des préréglages. **Aux étapes 1 et 2, choisir un agencement pré-remplit le parcours** : seules ses cartes restent retenues, la forme de la grille, ses cases vides et son habillage sont repris, et les parties de l'étape 2 sont **validées d'office**. Les réglages de l'algorithme restent ceux en place : le fichier ne les enregistre pas. Les liens intacts dans l'agencement restent actifs, les autres sont **désactivés** et un message le dit, pour qu'un calcul puisse partir de la grille. L'agencement est rangé dans une case : **« Suivant » s'allume dès l'exécution**, qui montre **un seul cliché, l'agencement**, et dont les boutons partent de lui : **« Lancer » continue après lui dans la même timeline**, qu'on peut toujours remonter jusqu'au point de départ. **Les quatre cases prises, le choix est refusé** et rien n'est touché ; un message demande d'en vider une. Pas de confirmation : le choix dans la liste est le geste explicite. **Aux étapes 3 et 4, le bouton du haut reste visible mais grisé** ; son infobulle renvoie au bouton « Tous les agencements… » sous les cases, qui ajoute un agencement aux cases sans rien remplacer d'autre. **Sans cartes chargées**, la liste se parcourt mais « Ouvrir » est grisé, avec une phrase qui dit de charger les cartes d'abord. **Quand des cartes de l'agencement manquent**, leurs noms s'affichent **en rouge** dans la liste de ses cartes, un rouge lisible en clair comme en sombre (demandé par l'utilisateur). ⚠️ **Revient sur le 2026-09-12** : l'étape 2 prend désormais la forme d'un agencement choisi depuis le début. Écarte : sauter directement à l'export, qui avait été retenu plus tôt le même jour puis remplacé par ce parcours pré-rempli ; un accès sur l'écran des cartes seulement ; reprendre aussi l'algorithme, faute de l'avoir dans les fichiers ; faire valider l'étape 2 partie par partie ; désactiver tous les liens, ou n'en toucher aucun au risque d'un lancement refusé ; une nouvelle timeline à partir de l'agencement ; pré-remplir quand même avec les cases pleines ; un bouton du haut actif ou masqué aux étapes 3 et 4 |
| 2026-09-13 | **Partir d'un agencement garde le recuit complet**, décidé par l'utilisateur : « ce n'est pas grave si ça défait l'agencement ». L'agencement repris est l'itération 0 de sa timeline : « Lancer » refait donc toute la phase chaude du refroidissement. Mesuré par la revue sur 60 cartes et 60 000 itérations : le score se dégrade d'abord de 96 à 113 %, puis revient au niveau de départ ou gagne jusqu'à 5,6 %. La température mesurée sur une grille déjà optimisée est aussi 3,3 fois trop haute (479 contre 146), mais la corriger seule ne change presque rien, la phase chaude étant la vraie cause. L'agencement de départ reste le premier cliché, et l'on peut y revenir. Écarte : une descente stricte depuis un agencement repris, qui ne défait rien mais gagne peu ; un recuit repris en fin de refroidissement. À rouvrir si l'on veut qu'un agencement repris ne fasse que s'améliorer |
| 2026-09-13 | **Un tutoriel par étape, onglet et fenêtre**, demandé par l'utilisateur, **confirmé, en cours d'implémentation** (six commits : le moteur, l'étape 1, l'étape 2, l'exécution, l'export, les fenêtres). Treize tutoriels. Retenu aussi, sur proposition : une zone absente de l'écran (galerie avant les cartes, groupes avant un calcul) a sa courte visite complémentaire à sa première apparition ; la visite de l'export ouvre chaque section qu'elle explique ; « ? » est grisé pendant une visite guidée ; Échap demande de passer ; les visites vues sont retenues dans les réglages de la machine ; les textes, en français et en anglais, tiennent dans un seul fichier pour être relus. Deux formes. **Visite guidée à la première visite de chaque page, onglet ou fenêtre** : le reste de l'interface est assombri et bloqué, chaque zone est entourée d'un contour plein et expliquée dans une bulle posée près d'elle, dans l'ordre où il faut la comprendre ; un clic passe à la suivante, et la visite s'arrête à la fin de la page. « Passer le tutoriel », en bas à droite, demande confirmation et propose une case « passer tous les tutoriels suivants ». **Mode d'aide** : un bouton rond « ? » sur la ligne du bas, à côté de la langue, cerné d'une légère aura bleue ; allumé, il entoure toutes les zones de la page, montre l'explication au survol, laisse l'interface utilisable, reste allumé d'une page à l'autre, et ne s'éteint qu'en recliquant. Les fenêtres ouvertes par-dessus ont leur propre « ? ». Un clic droit sur « ? » propose de revoir les visites guidées. Écarte : une interface utilisable pendant la visite, un bandeau de texte fixe, une seule visite de toutes les pages au premier lancement, le bouton dans la barre du haut ou dans le coin de chaque page, un mode d'aide en lecture seule ou qui s'éteint au changement de page, des tutoriels limités aux pages, des visites impossibles à revoir |
| 2026-09-13 | **Tutoriels de l'étape 1.** Deux visites : l'écran vide (bienvenue, télécharger, désigner un dossier, « ? ») et la galerie, à sa première apparition (galerie, extensions, recherche, boutons de masse, liens, compteur, mise à jour, avertissements s'il y en a, puis la barre du haut, « Suivant » et « ? »). **Aucune visite ne démarre pendant un chargement** : l'écran vide cède la place à la galerie en cours de route, la visite attend la fin. Les zones de la fenêtre sont présentées avec l'étape 1, et « ? » dans ses deux visites, parce qu'avec un dossier retenu l'écran vide n'est jamais vu. Tous les textes vivent dans `ui/tutorial_texts.py`, et **sont directs** : une phrase courte qui dit quoi faire (« Vous pouvez filtrer, inclure ou exclure par extension »), demandé par l'utilisateur à la relecture ; écarte les explications de deux ou trois phrases. « Passer le tutoriel » quitte le coin bas droit quand il couvrirait la zone expliquée ou sa bulle (« Suivant » en était caché). Écarte : présenter la fenêtre dans une visite à part, une visite pendant le chargement |
| 2026-09-13 | **Tutoriels de l'étape 2 : une visite par onglet**, à la première ouverture de chacun (Pages, Taille et cases vides, Taille des cartes et écarts, Emplacement, Paramètres avancés). La colonne des parties s'explique avec le premier onglet, là où l'on découvre comment l'étape se parcourt. Chaque onglet décrit ses zones lui-même ; les sections des paramètres avancés sont entourées sur leur partie visible dans la zone défilante, et l'avertissement de liens n'a de zone que s'il dit quelque chose. Textes dans le style retenu à l'étape 1 : une phrase courte, « Vous pouvez… » pour une possibilité. Écarte : une seule visite pour toute l'étape, qui aurait expliqué des onglets encore verrouillés |
| 2026-09-13 | **Tutoriels de l'étape 3.** « Lancement » présente aussi les deux onglets et la colonne des agencements gardés ; l'accueil et l'image partagent leur place, seul l'affiché a sa zone. « Multi-lancement » a sa visite, puis **une visite complémentaire des groupes** à leur première apparition, à la fin d'un multi-lancement regardé sur son onglet ; arrivés pendant qu'on regarde « Lancement », ils attendent qu'on y revienne. **Aucune visite pendant un multi-lancement** : l'image change sous la bulle. Le moteur mesure désormais une zone par le rectangle de l'élément rogné par ses parents, et non par sa région visible, que Qt vidait pour une liste défilante remplie par son contenu. Écarte : présenter les groupes dans la visite de l'onglet, où ils n'existent pas encore |
| 2026-09-16 | **Tutoriel de l'export : une visite**, qui **ouvre chaque section repliable quand elle l'atteint** et referme les autres (proposition acceptée le 2026-09-13). La zone est la section entière, qui grandit en s'ouvrant ; le contour se relit aussitôt. Ordre : aperçu, loupe, Présentation, Couleurs des vides, Coupe, Résolution, agencements gardés, avertissement s'il y en a un, résumé, bouton d'export. Le moteur gagne une **action d'arrivée** par zone, jouée une fois par visite, jamais par l'aide au survol, qui ne doit rien changer à l'écran. Écarte : une zone par réglage à l'intérieur des sections, et laisser la visite expliquer des sections repliées |
| 2026-09-17 | **Tutoriels des fenêtres**, dernier des six commits : la bibliothèque des agencements, l'éditeur de liens, la fenêtre d'export et celle d'un agencement gardé ont **chacune leur visite à leur première ouverture et leur propre « ? »**, à gauche de leur ligne de boutons, puisque celui de la fenêtre principale est hors d'atteinte tant qu'elles sont ouvertes. Même comportement que la fenêtre principale : « ? » grisé pendant la visite, aide au survol, clic droit pour revoir les visites, qui les réarme toutes (mêmes réglages de la machine). La bibliothèque explique « Partir de cet agencement » ou « Mettre dans une case » selon d'où elle est ouverte. Les tests écrivent les réglages des tutoriels dans un fichier à eux, visites passées d'office. Écarte : un « ? » commun à toutes les fenêtres, une visite rejouée à chaque ouverture |
| 2026-09-18 | **« Tous les agencements… » du haut est grisé pendant un calcul**, lancement simple ou multi-lancement, avec une infobulle qui dit d'attendre sa fin. Trouvé par l'audit de l'interface : revenu à l'étape 1 en plein calcul, un départ accepté n'était jamais montré à l'exécution, qui retrouvait le calcul précédent, et « Lancer » repartait d'une grille neuve. Écarte : montrer l'agencement à la fin du calcul, qui aurait remplacé sans prévenir la timeline d'un calcul tout juste fini, avec ses clichés non gardés |
| 2026-09-20 | **La fenêtre s'ouvre à 1440 pixels de large**, rognés à la place disponible sur l'écran, au lieu de 1100. Les groupes du multi-lancement portent le minimum de la fenêtre à 1434 (mesuré sur écran ; 1309 sans écran, les polices n'étant pas les mêmes) : la fenêtre s'élargissait d'un coup au milieu du travail, à la fin du premier lancement. Décidé par l'utilisateur : « c'est pas grave, on peut commencer dès maintenant à 1313 px par défaut ». Écarte : serrer l'onglet du multi-lancement, en laissant se couper le libellé du cliché choisi ou en réduisant la largeur minimale de l'image |
| 2026-09-20 | **Les déplacements de feuilles valent pour la forme courante**, et une autre forme les borne à la place libre de ses feuilles. Décidé par l'utilisateur : pas de report d'une forme à l'autre, « s'il y a d'autres formes, il faudra redéplacer la grille pour la nouvelle forme ». Exporter un agencement gardé d'une autre forme rejouait le déplacement sur des feuilles autrement chargées : l'aperçu montrait un bout de grille poussé à 340 mm que l'export, qui borne en écrivant, ramenait à 180, et c'est l'aperçu qu'on regarde avant d'imprimer. Écarte : recalculer les déplacements pour la nouvelle forme, et les effacer dès qu'une autre forme est demandée |
| 2026-09-20 | **Le fil de fer est retiré.** `WireframeView` ne servait plus à aucun écran depuis que l'aperçu des pages montre les illustrations : seuls dix tests la faisaient encore tourner. Ils sont portés sur `PagePreview`, l'aperçu réel, et un test de plus compare chaque case dessinée au plan de l'export, ce que les tests de clic ne pouvaient pas dire, le clic relisant la géométrie du dessin. Le module garde les pièces de dessin communes aux deux aperçus, couleurs, coupe en deux tons, numéro de feuille, et devient `ui/drawing.py`. Écarte : garder la classe pour mémoire, et supprimer ses tests avec elle, qui défendaient des règles toujours vivantes (finesse d'impression, colonnes et lignes qui repartent à chaque feuille, morceau déplacé, case vide rouge) |
| 2026-09-20 | **Une métrique améliorée, au choix : des parties par bord au lieu d'une moyenne.** Demandée par l'utilisateur. ⚠️ **Corrigée le 2026-09-21**, ligne suivante : cinq parties, et un dessin qui ne les coupe plus en deux niveaux. Une bande réduite à sa couleur moyenne ne dit rien de sa répartition : un bord rouge en haut et bleu en bas a la même moyenne que son inverse, et le score les déclarait identiques, distance nulle, quand la couture saute aux yeux. Chaque bande se découpe désormais, quand la case « Métrique améliorée » est cochée, en **parties recouvertes de moitié par leurs voisines**, comparées une à une à celles d'en face ; la distance du bord est la **moyenne** des leurs, et non leur somme, pour que les scores restent à la même échelle. L'aperçu des bandes montre le découpage, et la grille d'essai se réoptimise avec. Mesuré sur 60 vraies cartes : distance moyenne 106,5 -> 125,9, et le score d'un agencement optimisé 5 033 -> 8 097, les deux métriques ne se comparant donc pas. ⚠️ **Décochée par défaut** : elle est plus exigeante, et les agencements déjà gardés ont été jugés avec l'autre. La case entre dans la signature de reprise, comme l'épaisseur des bandes : prolonger un calcul après l'avoir cochée mêlerait deux métriques dans une seule timeline. Écarte : remplacer la métrique d'origine, et la somme des parties, qui aurait multiplié les scores par le nombre de parties sans rien changer à l'optimisation |
| 2026-09-21 | **Cinq parties par bord, et chacune prend toute l'épaisseur de la bande.** Corrige la ligne précédente, sur retour de l'utilisateur. Un bord est le **rectangle** collé à un côté : une partie en est une tranche entière, pas la moitié de son épaisseur. L'aperçu posait une partie sur deux dans la moitié basse de la bande, en appareillage de briques, pour que le recouvrement saute aux yeux : il montrait un découpage que le score ne fait pas. Les parties se dessinent donc **toutes au même niveau**, sur toute l'épaisseur, et le recouvrement ne se lit plus qu'à la teinte, le fond des bandes étant translucide. Le nombre passe de dix à cinq, choisi par l'utilisateur : à dix, sur une bande entière, on ne les distinguait plus. Mesuré sur 441 cartes : signatures 92 -> 156 ms, table des distances 12 -> 39 ms, pic de mémoire 7,9 -> 14,3 Mo. Écarte : garder le dessin en deux niveaux, plus lisible mais faux |
| 2026-09-21 | **Le nombre de parties se choisit, de cinq à dix.** Demandé par l'utilisateur. Un champ dans la phrase de la case, « mesurer chaque bande en N parties », grisé quand elle est décochée, comme un seuil d'arrêt l'est quand le sien ne l'est pas ; la ligne porte la même aura, verte quand elle compte. Dix est le défaut, voir la ligne suivante. Les bornes : en deçà de cinq la métrique n'a plus grand-chose d'amélioré, au-delà de dix chaque partie devient trop étroite pour se voir sur l'aperçu. Le nombre refait les signatures et l'aperçu comme la case elle-même, voyage dans les préréglages, et entre dans la signature de reprise par `Session.edge_parts()`, qui porte désormais la case **et** le nombre. Écarte : un champ libre sans bornes, qu'un préréglage écrit à la main pousserait à une partie par pixel |
| 2026-09-21 | **Dix parties par défaut**, décidé par l'utilisateur après mesure. Les scores de deux découpages ne se comparant pas, la comparaison passe par deux arbitres neutres : l'écart réel de pixels à la couture, et une métrique à vingt parties. **Justesse** : corrélation de rangs entre distance prédite et écart réel, sur les 14 280 coutures possibles de 120 cartes, 0,799 à une partie, 0,852 à cinq, 0,875 à dix, 0,895 à vingt, sans exception. **Résultat** : sur huit graines, même grille de départ et même budget, l'écart de pixels moyen tombe à 118,85 à une partie, 117,35 à cinq, 115,96 à dix ; dix bat cinq sur sept graines sur huit, écart apparié 1,28 point pour une erreur type de 0,50, soit 1,1 %. ⚠️ **Le gain est réel mais petit**, invisible à l'œil sur le poster rendu, à côté des 31 % que gagne l'optimisation elle-même : on prend dix parce que le surcoût ne se sent pas, pas parce que le poster change. Mesuré sur 120 cartes en 12×10, pas sur les 441 en vraie grandeur |
| 2026-10-19 | **Recliquer un dossier visé le relâche**, à l'étape 1. Demandé par l'utilisateur. En sélection étendue, Qt ramène au contraire la sélection au seul élément cliqué : viser une extension puis vouloir revenir à tout obligeait à traverser la colonne jusqu'au bouton « Afficher tous les dossiers », alors que recliquer est le geste qu'on tente d'abord. Sans sélection, la galerie remontre tout, ce qu'elle faisait déjà. **Le clic simple seul** : avec une touche de modification Qt fait ce qu'il faut, et la majuscule resserre une plage là où relâcher retirerait l'élément du milieu. L'élément cliqué reste le **courant** bien que désélectionné, sans quoi la flèche du clavier repartirait d'ailleurs. ⚠️ **Le double-clic relâche aussi**, corrigé le même jour sur retour de l'utilisateur : deux clics rapprochés ne font pas deux pressions, Qt envoie un double-clic, et il fallait espacer les clics d'une demi-seconde pour que le geste prenne. Quel que soit l'état de départ, un double-clic laisse le dossier relâché, règle qui se dit en une phrase. ⚠️ **Ce que cela coûte** : on ne peut plus commencer un glissement de sélection sur un dossier déjà visé, la pression le relâchant au lieu d'ouvrir le geste ; commencer sur un dossier non visé marche comme avant |
| 2026-10-19 | **L'anglais devient la langue par défaut, et les noms suivent la langue.** Demandé par l'utilisateur. L'application s'ouvre en anglais quelle que soit la langue du système, le français reste au menu, et **le choix est retenu** dans les réglages au lieu d'être redécidé à chaque démarrage. Le code garde ses textes français traduits vers l'anglais : l'effort porte sur la qualité des 475 traductions, non sur l'inversion de la langue source, qui aurait fait suivre tout le fichier de traduction et les tests. ⚠️ **Les noms de cartes et d'extensions viennent désormais du catalogue** : l'application ne le lisait que pour télécharger, et affichait le nom de fichier, un slug français, et le nom de dossier pour l'extension. `cards.json` porte déjà les noms de cartes en deux langues mais **aucun nom d'extension** : il passe en **version 5** pour les accueillir, donc la balise du miroir devient `cards-v5` et il faut republier. **Aucune compatibilité avec la v4**, il n'y a qu'un utilisateur. Les noms restent **en infobulle** et non sous les vignettes, pour ne pas changer la densité de la galerie ni son coût d'affichage ; la **recherche porte sur les deux langues et sur le nom de fichier** ; **sans catalogue**, un dossier d'images quelconque garde l'affichage du nom de fichier. Écarte : réécrire les 475 textes en anglais dans le code, les noms sous chaque vignette, et une table de noms d'extensions dans le code plutôt qu'au catalogue |
| 2026-09-12 | **Ouvrir un agencement reprend son habillage.** Décidé par l'utilisateur. Papier, feuilles, tailles, couleurs, chevauchement, repères et finesse enregistrés avec lui sont reposés par « Mettre dans une case », pour qu'un agencement partagé redonne le même poster. L'habillage étant commun aux quatre cases, il remplace celui qui était en place, et une finesse ainsi reposée compte comme choisie. Il ne l'était jamais : `apply_presentation` existait sans être appelée. Rien n'est touché quand aucune case n'est libre. ⚠️ **Un habillage relu n'est pas digne de foi** : un agencement se partage et se modifie à la main, et sa lecture ne vérifiait que la grille. Reproduit : une couleur entière ou un chevauchement en texte levaient une exception une fois la case remplie, une finesse « haute » ou -2 feuilles s'installaient dans la session. Chaque champ est vérifié, type, bornes des champs qui le règlent, valeur finie ; ce qui passe est repris, le reste est écarté et nommé dans un avertissement, par le nom qu'il porte dans le fichier. L'agencement s'ouvre quand même, sa grille étant valide : refuser un poster pour une couleur mal écrite serait disproportionné. Écarte : garder l'habillage courant, qui ne laissait celui du fichier que pour mémoire ; demander à chaque ouverture |
| 2026-09-12 | **Un seul chargement de cartes à la fois.** Rien n'empêchait d'en lancer un second pendant le premier : l'écran vide gardait « J'ai déjà les cartes » et « Télécharger » actifs jusqu'au premier lot. Les deux fils versaient alors leurs lots dans la même session, chacun numérotant ses cartes à partir de zéro. Mesuré : 24 cartes pour deux dossiers de 12, indices en double, et des distances qui désignaient d'autres cartes sans la moindre erreur. Les quatre gestes qui lancent un chargement se grisent pendant, comme ils le faisaient déjà pendant un téléchargement, et `load` refuse un second appel. Écarte : annuler le premier au profit du second. Le chargeur annulé n'émet ni fin ni échec, son fil ne s'arrêterait pas de lui-même, et lâcher sa référence ferait abandonner le processus par Qt à la fermeture |
| 2026-09-12 | ⚠️ **Deux noms que le disque confond sont le même nom.** Le disque de macOS ignore la casse et la forme des accents : « Essai » et « essai » y sont un seul fichier. Mesuré : renommer l'agencement « Essai » en « essai » effaçait son fichier ; importer « PREMIER » écrasait « Premier » ; enregistrer le préréglage « essai » écrasait « Essai » sans confirmation. Agencements et préréglages se comparent désormais comme le disque, casse et accents confondus. Un agencement peut **changer sa propre casse** sans devenir « essai (2) ». Enregistrer sur un préréglage homonyme demande confirmation en le nommant, puis le **remplace vraiment**, sur tout disque : là où la casse compte, les deux fichiers coexistaient. Renommer vers un nom pris sélectionne le nom **rendu**, « B (2) », et non le nom tapé, qui désignait l'autre agencement. Une erreur disque au renommage, à l'import ou à la suppression est dite au lieu de sortir sans message |
| 2026-09-12 | **Le menu des agencements s'ouvre sur sa liste, et l'aperçu arrive ensuite.** Mesuré sur dix agencements de 441 cartes : 33,9 s avant que la fenêtre paraisse, dont 23 s à compter les cartes absentes de chacun. ⚠️ **La cause n'était pas l'image** : chercher une carte par son chemin refaisait un `relpath` sur tout le catalogue, et le menu en cherchait 441 par agencement. Une table des chemins, refaite quand un lot arrive ou qu'un autre dossier remplace le premier, ramène l'ouverture à 26 ms. **Seul l'agencement sélectionné charge son aperçu**, en fond, une animation tournant à sa place : 250 ms sur 441 cartes. Titre, cartes manquantes et liste des cartes s'affichent sans l'attendre, et l'ancienne image s'efface aussitôt la ligne quittée, sans quoi elle se lirait sous le nouveau titre. Un seul calcul à la fois, le dernier demandé : parcourir la liste au clavier aurait sinon empilé autant de mosaïques de 62 Mo. La fenêtre attend l'aperçu en cours pour se fermer, et celui-ci s'abandonne à sa rangée suivante : Qt abandonne le processus si l'on détruit un fil en plein calcul. Écarte la vignette de chaque agencement dans la liste, qui aurait refait le coût évité |
| 2026-09-06 | **La finesse d'impression part au maximum utile**, et non aux 300 DPI du départ : c'est la valeur que l'on veut presque toujours, la seule qui rende tout le détail des images sans peser pour rien. Elle suit ce maximum tant que personne n'a posé la sienne ; un chiffre tapé, ou reposé par un agencement gardé, la fige. Le maximum suivi est le maximum **utile**, jamais le plafond levé par « Aller plus loin » : cocher la case pour débloquer le champ aurait quadruplé le poids du fichier sans rien demander. Arrivée au plafond, une phrase ambre le dit sous le champ, et Fusion éteint la flèche du haut, mesuré à 120 contre 174 en clarté. ⚠️ **Sans carte il n'y a pas de maximum** : l'écran d'export se construit avant le chargement, et le plafond sans source vaut 1200, qu'on aurait posé pour de bon |
| 2026-09-06 | **La barre d'état disparaît, ses messages passent sur la ligne de navigation.** Une `QStatusBar` réservait une bande vide au bas de la fenêtre pendant tout le temps où rien n'avait à se dire, et éloignait « Précédent » et « Suivant » du bord. Les messages passagers, huit secondes, tiennent dans la place libre entre le choix de la langue et les boutons, en gris neutre : elle n'était occupée que par un ressort. ⚠️ **Le texte est coupé par la fin**, et c'est le texte coupé qui donne sa taille voulue : une liste de fichiers écrits n'élargit donc pas la fenêtre et ne repousse pas « Suivant ». Le message entier reste en infobulle |
| 2026-09-02 | **On ne quitte pas l'étape 1 sans cartes, ni pendant qu'elle en charge.** Les cartes arrivent par lots : dès le premier, le jeu n'était plus vide et « Suivant » s'allumait, alors que la moitié des extensions manquait encore. On passait alors à l'étape 2 pour y dimensionner une grille sur un nombre de cartes qui montait derrière, et la grille proposée au premier passage ne se propose **qu'une fois**. Un téléchargement en cours compte pareil : il se termine par un chargement. ⚠️ Le verrou tient à un **drapeau**, non à l'état du fil : on ne lâche pas la référence d'un `QThread` inachevé, et `isRunning()` peut être encore vrai à l'instant où le chargement s'annonce fini, le bouton serait resté éteint sans plus rien pour le rallumer |
| 2026-09-02 | **Les onglets de l'étape 2 portent la couleur de leur état**, libellé compris : la pastille seule tient sur vingt-deux pixels au bord de la colonne, et sur un écran large l'œil est à l'autre bout. Trois états et non plus deux : ⚠️ **la croix rouge est réservée à ce qui bloque**, des cartes qui ne tiennent pas dans les pages, des cases vides pas toutes posées. L'ambre dit « pas encore fait », ce qui n'est pas une faute : au premier passage tout est ambre, et un écran de croix rouges accueillerait l'utilisateur comme un formulaire raté. Repliée, la famille « Grille » prend le **pire** état de ses trois onglets : une croix cachée sous un groupe fermé serait exactement ce qu'on ne veut pas rater |
| 2026-09-05 | **Le dialogue d'export se dégorge : il ne garde que l'écriture.** Format, **dossier** et **nom de base**, les feuilles y ajoutant « page1 », « page2 » ; la qualité JPEG reste, elle appartient au format. ⚠️ **Le chemin se coupe en deux** : un champ unique mélangeait dossier et nom, et l'extension y menait sa vie, on pouvait laisser « .png » en ayant choisi JPEG. Les noms de fichiers passent de « poster_1of2 » à **« poster_page1sur2 »**, et gardent leur ligne et colonne sur plusieurs rangées. Le reste **remonte dans les onglets**, devant l'image : un onglet **« Coupe »** neuf, entre les couleurs et la résolution, porte le chevauchement et les repères, inertes quand il n'y a qu'une feuille ; **« Images d'origine »** rejoint la résolution. ⚠️ **La finesse s'arrête au maximum utile**, et une case « Aller plus loin » lève la borne : on montait à 1200 dpi sans rien gagner qu'un fichier quatre fois plus lourd. La source commande ce maximum, les vignettes valant le quart des images d'origine. ⚠️ Le dépassement se compare à la valeur **arrondie**, celle qui borne le champ : posé exactement sur le plafond, on lisait qu'on était déjà au-delà |
| 2026-09-05 | ⚠️ **« Ajuster » devient un mode, et rend la souris à la grille.** Le bouton garde son mot mais reste **enfoncé**, en bleu : tant qu'il l'est, le clic tiré déplace la mosaïque **dans sa feuille**, comme à l'onglet « Emplacement de la grille », curseur en main comprise ; éteint, il rend le glissement à la vue, qui se promène dans l'image. Les deux gestes sont le même, cliquer et tirer : il faut donc dire lequel on veut, et un bouton enfoncé le dit tout du long. L'ajustement du zoom, qu'il faisait avant, se tape dans son champ, à 100 %. ⚠️ Le cadre défilant **cesse d'intercepter** le clic dans ce mode, sans quoi l'aperçu ne le recevrait jamais |
| 2026-09-05 | **L'export dit ce qui déborde, et son bouton porte l'aura.** La grille est arrêtée, mais l'écart, la taille des cartes et le nombre de feuilles se règlent encore là : on pouvait, d'un clic, pousser des cartes hors des pages sans que rien ne le dise. Une phrase rouge le dit et **le bouton d'export se grise** : écrire un poster amputé n'a pas de sens. Le bouton porte l'**aura** qu'avait « Suivant », verte quand on peut écrire, rouge et plus discrète quand il manque quelque chose. **« Suivant » disparaît à la dernière étape**, sa place restant tenue : sans cela « Précédent » glissait vers le bord droit en arrivant à l'export, et sautait de nouveau en revenant |
| 2026-09-05 | ⚠️ **Une case se cale sur les pixels par ses bords, jamais par sa taille.** `QRectF.toRect()` arrondit la position et la taille **séparément** : deux cases voisines se rejoignaient à un pixel près, et sans écart des lignes du fond traversaient la mosaïque, changeant de place à chaque cran de zoom. Mesuré : **73 des 74 hauteurs essayées** en montraient, jusqu'à 280 pixels de fond à l'intérieur du dessin. En arrondissant les **deux bords**, le bord droit d'une case tombe sur le bord gauche de la suivante, qui est le même nombre |
| 2026-09-05 | **Trois défauts du caméléon et de la loupe, tous vus à l'écran.** ⚠️ **Une ligne blanche d'un pixel longeait chaque carte** : les rectangles se calculent en flottants et se dessinent en entiers, et entre l'arrondi de la carte et celui de l'écart il restait par endroits le fond de la feuille. Les écarts se peignent **avant** les cartes : on les élargit d'un pixel de chaque côté, et les cartes recouvrent le débord. ⚠️ **Deux cases voisines dans la grille ne le sont pas toujours sur le papier** : à la coupe, la place qui reste peut faire plusieurs centimètres, et le dégradé s'y étirait en une large bande. L'aperçu vérifie désormais la **feuille**, comme l'export le faisait déjà, et borne l'écart dessiné à l'écart **réglé**. ⚠️ **Un pavé tactile envoie aussi des événements de molette** : le glissement à deux doigts zoomait au lieu de promener l'image. On le reconnaît à son delta **en pixels**, qu'une molette crantée ne donne jamais, et le **pincement** arrive en geste natif, jamais en molette. Le pourcentage devient un **champ** : atteindre 400 % au bouton demandait sept clics |
| 2026-09-05 | ⚠️ **Le mode caméléon : les vides prennent la couleur de ce qui les borde.** Un écart entre deux cartes devient un **dégradé** tiré d'un bord à l'autre, **pixel par pixel** et non d'une moyenne à l'autre : le raccord suit les motifs, un ciel reste bleu en face du ciel. Une **croisée**, le carré où deux écarts se rencontrent, mélange ses **quatre** coins en bilinéaire, un dégradé à une dimension y faisant une couture avec l'écart voisin. La couleur d'une **case vide** compte comme celle d'une carte. Deux interrupteurs séparés : les **écarts**, et le **pourtour de la grille**, une bande large comme l'écart qui va du bord des cartes au fond. ⚠️ **Le bord se lit d'un seul tenant** : une bande par carte laissait un trou au-dessus de chaque écart, un liseré à créneaux, et les quatre coins laissés au fond faisaient autant d'encoches. Le calcul vit dans `chameleon.py`, et **les deux consommateurs s'en servent** : l'export au pixel, l'aperçu en seize pas que Qt étire. La couleur « Entre les cartes » est **grisée** tant que le caméléon tient les écarts, non retirée : on voit ce qu'on retrouvera. Une **pipette par couleur** prélève dans le dessin, `grab()` donnant exactement ce que l'œil voit, dégradés compris ; elle est **dessinée au QPainter**, ni l'émoji goutte ni les caractères de dessin n'existant dans les polices de tous les systèmes |
| 2026-09-05 | **« Présentation » se lit en trois blocs séparés d'un trait** : la largeur de la carte avec ses deux boutons, l'écart entre les cartes, puis le centrage. ⚠️ Tout à la file, on cliquait « Au plus grand » en croyant agir sur l'écart au-dessus duquel il se trouvait ; les intitulés reprennent leurs mots entiers, la place ne manque plus |
| 2026-09-05 | **La section « Présentation » se resserre.** Deux petits champs sur une seule ligne, « Largeur (mm) » et « Écart (mm) » : les grands compteurs de l'étape 2 prenaient cent cinquante pixels de haut chacun, alors qu'ici on ne pose pas la mise en page, on la retouche. Trois boutons courts, **« Taille réelle »** et **« Au plus grand »** côte à côte, **« Centrer »** seul et centré dessous. « Taille réelle » est neuf : il pose les 63 mm d'une vraie carte, la mosaïque en taille de collection, ce qui n'était atteignable que par le champ |
| 2026-09-05 | **L'étape d'export se réorganise autour de l'image.** Une phrase en gras ouvre l'écran, « Derniers ajustements avant l'export ». Les trois onglets deviennent des **sections rétractables à gauche**, **une seule ouverte à la fois** : deux dépliées font défiler la colonne et l'œil ne sait plus où regarder. Elles gardent une **largeur fixe**, les champs passent en colonne et les paragraphes d'explication disparaissent, un champ un peu large repoussant l'image. À droite, les quatre cases, le résumé et le bouton d'export ; **au milieu, l'image seule**, qui prend tout le reste. Elle se zoome à la **molette autour du curseur** et se promène au **glissement**, avec une loupe posée par-dessus, en bas à droite : une barre en dessous lui aurait repris la hauteur qu'on vient de lui donner. ⚠️ **Le zoom quitte la section « Résolution »** : il porte sur l'image, pas sur le fichier à écrire, et se trouvait à trois clics de ce qu'il agrandit. ⚠️ **Le glissement ne déplace plus un bout de grille ici** : `PagePreview` ignore le clic quand elle n'a rien à poser, sans quoi son cadre ne recevait jamais le geste. ⚠️ **Et les gestes se prennent sur l'aperçu, pas sur le cadre** : c'est lui que la souris survole, si bien que ni le clic ni la molette n'arrivaient au cadre qui les écoutait, et rien ne bougeait. Le cadre l'écoute donc par un **filtre d'événements**, l'écart de glissement se lit en coordonnées **écran**, celles du widget bougeant avec lui à mesure qu'il défile, et l'aperçu porte la **croix directionnelle** pour dire qu'il se déplace |\n| 2026-09-05 | ⚠️ **Un agencement s'enregistre pour de bon, et se partage.** L'idée d'une **graine** est abandonnée : rejouer un calcul de plusieurs minutes exigeait les mêmes cartes, les mêmes réglages, aucun arrêt sur le temps et la même machine, et le dernier bit d'un flottant suffisait à faire diverger la suite. On garde donc le **résultat**. Un fichier JSON par agencement : la **liste des cartes employées**, désignées par chemin comme dans les préréglages, une grille qui les référence par rang, `-1` pour une case vide, et l'**habillage** réglé pour l'imprimer. 441 cartes tiennent en 25 Ko. Les quatre cases restent le choix du moment ; **tout ce qu'on enregistre part aussi dans une bibliothèque**, à côté des préréglages, sous un nom posé sans rien demander, « 21 × 21, 2026-09-05 18:40, score 57658 », renommable. Un **menu** les montre toutes : aperçu de la mosaïque avec une **croix rouge** sur les cartes absentes, liste des cartes employées les manquantes en tête, et les gestes, mettre dans une case, exporter en JSON, importer, renommer, supprimer avec confirmation. ⚠️ **Un agencement auquel il manque une carte ne s'ouvre pas** : amputé, ce n'est plus celui qu'on a partagé ; il se montre et se dit, mais ne passe pas à l'export. ⚠️ `CardSet.subset` **trie** les indices : la grille se retraduit au retour, sans quoi la mosaïque montrerait les bonnes cartes aux mauvaises places |
| 2026-09-05 | ⚠️ **Repolir un widget ne le repeint pas**, et `theme.mark` ne le demandait nulle part. Qt recalculait le style et laissait à l'écran les pixels d'avant : le cadre vert d'une case choisie restait sur la précédente, et seul un événement étranger, un survol, un redimensionnement, finissait par le déplacer. Trois versions de la règle d'allumage ont été écrites avant de trouver que le défaut n'était pas là. ⚠️ **Rien ne le montrait dans les tests** : `grab()` redessine tout, toujours, et l'écran capturé était donc juste alors que l'écran réel ne l'était pas. La non-régression compte les tours de dessin d'un widget **posé à l'écran**. ⚠️ Le repeint passe par `QWidget.update(cible)` et non `cible.update()` : une vue de liste a son propre `update(index)`, qui masque celui du widget et réclame un argument |
| 2026-09-05 | **Quatre agencements gardés au lieu de cinq**, et le cadre vert ne dit plus que la **case choisie**. Quatre cases tiennent en colonne sans la faire défiler, et la cinquième n'ajoutait rien à comparer. ⚠️ **Le cadre s'allumait tout seul**, d'abord à la sauvegarde, puis sur le cliché affiché : dans les deux cas personne ne savait plus ce qu'il désignait, et il restait allumé, le cliché gardé étant celui qu'on venait de regarder. Il ne s'allume désormais **que sur un clic de case**, à l'exécution comme à l'export, et ne s'éteint que si l'on en choisit une autre ou si la sienne est vidée. Garder n'est pas choisir |
| 2026-09-05 | **La colonne des agencements gardés se règle sur trois points.** ⚠️ **Le cadre vert dit une case ouverte, pas une case gardée.** Il s'allume quand on va **sur** un agencement, en cliquant sa case ou en ouvrant sa fenêtre, et s'éteint dès que l'écran montre autre chose. Allumé par la sauvegarde, il ne s'éteignait plus : le cliché gardé est celui qu'on venait de regarder. Le cliché se reconnaît par son **numéro d'itération et sa grille**, deux calculs pouvant passer par la même itération sans y ranger les mêmes cartes. À l'export, même règle : la case cerclée est celle dont l'agencement est affiché. ⚠️ **Un agencement que la timeline n'a plus s'ouvre dans une fenêtre à part**, zoomable, sous un avertissement ambre « L'agencement n'est plus dans la timeline » : le curseur ne bouge pas, le montrer au plus proche donnerait à voir autre chose que ce que la case promet. ⚠️ **La croix demande confirmation** : elle est à quelques pixels de la vignette, et ce qu'elle efface ne se retrouve pas, aucun calcul ne redonnant deux fois le même agencement |
| 2026-09-05 | **Gromago-ex au-dessus de Mordudor**, `b2a-114` et `b2a-096`, quatrième lien fourni d'office et second lien vertical : la forme évoluée domine, comme la lignée d'Arcko |
| 2026-09-05 | **L'export quitte pour de bon la vue d'exécution**, et trois défauts de la mise de côté sont corrigés. Le bouton « Exporter ce cliché » disparaît : l'étape 4 écrit, l'exécution calcule. Toute la machinerie suit, dialogue, barre de progression, annulation, et surtout l'**arrêt du fil** avec ses garde-fous : une référence n'est lâchée que si son fil est réellement terminé, sans quoi la fenêtre se ferme dessus et Qt abandonne le processus. `RunStep.shutdown` n'a donc plus qu'un fil à arrêter. ⚠️ **« Enregistrer » se réveille au premier cliché**, et non au démarrage du calcul, où la timeline est encore vide : il restait éteint tout le calcul, et seul un « Prolonger » le rallumait. ⚠️ **Relancer ne vide pas la colonne** : ce qu'on a mis de côté porte sa grille et son jeu de cartes, un calcul neuf ne peut pas le refaire. ⚠️ **Les cases défilent** : cinq d'affilée réclament sept cents pixels de haut, et posées telles quelles elles imposaient cette hauteur à tout l'écran, jusqu'à ce que l'image du calcul ne tienne plus. La vignette prend enfin toute la hauteur de sa case, la croix étant **posée par-dessus** au lieu de lui manger un rang |
| 2026-09-05 | ⚠️ **Une quatrième étape : « Export ».** L'application passe de trois écrans à **quatre**, Cartes, Paramètres, Exécution, **Export**. On y arrive avec au moins un agencement gardé, et **la première case s'ouvre d'office** : un écran d'habillage sans agencement n'aurait rien à montrer, et la colonne n'est pas un menu qu'on doit penser à ouvrir. Au centre, **les feuilles portent l'agencement pour de vrai**, vignettes comprises : le fil de fer ne dit rien d'une couleur de fond. À droite, les **mêmes cinq cases** qu'à l'exécution, sans leur croix, retirer sous ses propres pieds l'agencement affiché n'apportant rien. Trois onglets, du même style que l'étape 2 mais **sans validation**, un état neutre plutôt qu'une coche verte : **« Présentation »**, largeur d'une carte, écart, feuilles et centrage ; **« Couleurs des vides »**, autour de la grille, entre les cartes, cases vides ; **« Résolution »**, la finesse, le nombre de pixels par feuille et un zoom dans une zone défilante. ⚠️ **La forme de la grille ne s'y règle plus** : la changer déferait l'agencement trouvé. ⚠️ **La couleur des écarts n'est pas celle du fond** : l'export peint l'étendue de la mosaïque avant d'y coller les cartes, si bien qu'elle ne se voit que dans les écarts ; `PosterSettings.gap_colour` vaut `None` par défaut, ce qui s'en remet au fond, la ligne de commande ne connaissant qu'une couleur |
| 2026-09-05 | ⚠️ **L'utilisateur garde jusqu'à cinq agencements avant l'export.** Un bouton « Enregistrer » range le cliché affiché dans la première case libre, et une **colonne de cinq cases** longe l'image : une vignette de la mosaïque, un clic pour y retourner, une croix pour la vider. **« Suivant » ne s'allume qu'à partir d'une case gardée** : l'export part des agencements retenus, pas du cliché affiché. ⚠️ **Le jeu de cartes fait partie de l'agencement** : la grille indexe le sous-ensemble retenu au calcul, et sans lui les mêmes nombres désigneraient d'autres cartes dès que la sélection change ; c'est une référence, l'objet est partagé avec la timeline. ⚠️ **Une case garde son rang** : vider la deuxième ne fait pas remonter la troisième, une colonne qui se réordonne sous la souris ferait cliquer sur autre chose que ce qu'on visait. La sixième sauvegarde est **refusée**, rien n'est écrasé sans qu'on le demande. ⚠️ **Le rang d'un cliché ne survit pas à l'élagage** de la timeline : une case retrouve le sien par son **numéro d'itération**, et à défaut montre l'agencement gardé sans bouger le curseur |
| 2026-09-05 | **L'exécution s'ouvre sur un bouton « Lancer le calcul » au milieu de l'écran**, tant que rien n'a tourné. Une phrase d'attente seule laissait chercher où l'on lance : le « Lancer » de la barre du bas se perd dans une rangée de six boutons, tous éteints sauf lui. L'accueil cède la place à l'image dès le premier cliché, et le geste est le même que celui de la barre. Une **pile** plutôt qu'un texte posé dans le label de l'image : un bouton ne se met pas dans un `QLabel`, et l'accueil n'a que faire d'une zone défilante. ⚠️ Au passage, **« Pause » et « Arrêter » naissaient actifs**, cliquables sans effet tant qu'aucun calcul ne tourne |
| 2026-09-05 | **L'onglet des paramètres se lit en trois parties encadrées**, et la métrique se montre à deux cartes. Trois blocs de texte à la suite se lisaient comme un seul : chaque partie a désormais son cadre, **« La métrique »**, **« Fréquence de sauvegarde »**, qui ne porte que la ligne des clichés, et **« Paramètres de l'algorithme »**. La description de la métrique dit ce qu'elle **est**, un score tiré des bandes voisines de deux cartes, et ce que l'algorithme en fait, déplacer les cartes pour le meilleur score d'ensemble ; « Épaisseur » devient « Épaisseur des bandes ». ⚠️ **L'aperçu montre deux cartes côte à côte, et une flèche à deux pointes entre les bandes qui se touchent** : une carte seule surlignait quatre bandes sans dire à quoi elles servaient, alors que le score n'existe qu'**entre** deux cartes |
| 2026-09-05 | **La métrique rejoint les paramètres, et l'onglet « Recherche » disparaît.** Il ne portait que l'épaisseur des bandes et son aperçu ; séparée des réglages qui s'en servent, la mesure obligeait à l'aller-retour pour comprendre l'un par l'autre. L'onglet unique se lit maintenant en deux temps : **« La métrique »**, son explication sur toute la largeur puis l'épaisseur à gauche et l'aperçu à droite, la cause et l'effet sur la même ligne ; puis **« Paramètres de l'algorithme »**, le paragraphe de vocabulaire et les phrases. ⚠️ **L'algorithme n'a plus de famille dans le menu** : un intitulé pliant qui promet une liste n'aurait qu'un enfant à plier, et son trait ne relierait rien. **Chaque ligne d'arrêt porte l'aura de son état**, comme « Suivant » : verte quand elle compte, rouge et plus discrète quand elle est éteinte. ⚠️ Il lui faut un **cadre opaque** à border, une aura posée sur un fond transparent ne halo que les lettres une par une ; et les constantes de l'aura passent dans `theme` avec `set_glow`, deux réglages du même signal auraient fini par diverger |
| 2026-09-05 | ⚠️ **« Paramètres avancés » devient un texte, et les réglages vivent dedans.** Sept fiches « titre, paragraphe, champ » se lisaient comme sept décisions à prendre avant de pouvoir lancer quoi que ce soit. L'onglet s'ouvre maintenant sur un **avertissement ambre** : les valeurs par défaut suffisent presque toujours, on peut passer directement à la suite. Vient un paragraphe qui explique l'algorithme avec ses mots en gras, **itération**, **échange**, **métrique**, **retenu**, **agencement**, **arrêt**, et ces mots-là sont **ceux que les réglages réemploient** : le vocabulaire s'apprend une fois. Chaque réglage est ensuite un mot dans une phrase : « L'algorithme utilisé est *le recuit simulé* », « il a fait *1 000 000* itérations », « un agencement sera enregistré tous les *10* échanges retenus ». Les arrêts se cochent ligne à ligne, et celui des **itérations est coché et non débrayable** : les autres ne font que couper plus tôt, un calcul sans borne n'existe pas. ⚠️ **Les mots d'une ligne à cocher appartiennent à la case** : une case nue n'offre que douze pixels à viser, et cliquer la phrase ne ferait rien ; l'exception est la case désactivée des itérations, qui griserait la phrase décrivant le réglage actif. La phrase de la tolérance se grise avec son champ en descente stricte, elle promettrait sinon un comportement que le calcul n'aura pas. ⚠️ Une phrase se traduit **en une seule chaîne** portant `%1`, coupée à l'affichage autour de son champ, sans quoi l'ordre des mots serait figé sur le français ; et seule la **fin** de phrase se replie, le début restant collé à son champ, sinon une ligne un peu longue faisait apparaître une barre de défilement horizontale |
| 2026-09-05 | ⚠️ **Aucun tiret cadratin nulle part.** Ni « — » ni « – », dans aucun texte du projet : interface et traductions, commentaires et docstrings, messages de commit, `SPEC.md`, `TODO.md`, `README.md`, et les réponses de l'assistant. La ponctuation ordinaire dit la même chose : deux-points pour annoncer, virgule pour l'incise, parenthèses pour l'aparté, point pour couper. Le trait d'union des mots composés et les puces de liste ne sont pas concernés. La règle est écrite dans `CLAUDE.md`, section « Écriture des textes ». Le nettoyage a touché **661 occurrences** dans 65 fichiers ; toute nouvelle occurrence est une régression. ⚠️ Une passe de remplacement à l'échelle du fichier avait mangé des tranches numpy (`a[:, None]`) et des formats (`{n:,}`) sur des lignes sans tiret : la correction ne touche **que** les lignes qui en portent un. Deux textes d'interface changent de forme plutôt que de ponctuation : le compteur de clichés affichait « — » faute de timeline, il dit maintenant « aucun cliché », et les cellules de tableau qui portaient un tiret nomment ce qu'elles veulent dire (« aucun », « impossible ») |
| 2026-09-05 | ⚠️ **L'algorithme rejoint les paramètres, et l'étape 2 se renomme.** Il avait son écran à lui, entre la mise en page et l'exécution ; il n'avait pourtant rien de plus à décider, ce sont des paramètres comme le papier et la grille, et les séparer obligeait à traverser une étape entière pour revenir changer une durée. L'application passe de quatre étapes à **trois** : Cartes, **Paramètres**, Exécution. La colonne d'onglets porte désormais **deux familles** : « Grille » et « Algorithme », chacune avec son trait, un trait unique aurait traversé le second intitulé en prétendant que tout descend du premier. Deux onglets : **« Recherche »**, l'épaisseur des bandes et son aperçu, seul réglage de l'algorithme qui se **voie** ; **« Paramètres avancés »**, les sept autres, chacun **précédé de son explication**, ce que c'est, à quoi ça sert, ce que ça change, chiffres mesurés à l'appui. ⚠️ Le texte fait partie du réglage : « tolérance d'acceptation : 0,30 » ne dit rien à personne, pas même à qui a écrit le programme six mois après |
| 2026-09-05 | **Les cases vides sont déjà transparentes pour l'algorithme**, vérifié, non modifié. `grid_score` écarte toute paire dont l'une des deux cases est vide, `local_score` fait de même, l'optimiseur ne prend jamais une case vide comme source et ne recouvre jamais un trou figé. Un trou est donc un **bord** : il ne coûte rien, ne rapporte rien, et coupe simplement le voisinage. Sa couleur n'est que d'affichage, et quitte les réglages pour l'étape d'export à venir |
| 2026-09-05 | **Les « grilles qui tiendraient » disent où est la sortie quand aucune ne convient** : un avertissement ambre en gras sous la liste, « ajoutez des feuilles pour qu'aucune carte ne reste en trop ». Une proposition qui laisse des cartes dehors n'en est pas vraiment une, c'est la meilleure à cette taille de carte, mais l'appliquer amputerait le poster, et rien ne le disait. ⚠️ **Il ne paraît que si elles laissent toutes des cartes dehors**, et non dès que l'une le fait : les propositions sont classées par nombre de cartes placées, si bien qu'une seule qui les loge toutes passe en tête et que les plus petites qui suivent en laissent forcément, avertir sur l'une d'elles reviendrait à avertir presque toujours, y compris quand le premier choix tombe pile poil |
| 2026-09-05 | **L'onglet des tailles dit aussi quand des cartes sortent des pages**, en une seconde phrase rouge et bloquante, qui s'ajoute à celle du compte des cases. La place sur le papier appartient à l'onglet des tailles de carte, qui la règle ; mais c'est en **agrandissant la grille** qu'on la fait déborder, et l'onglet où l'on agrandit ne peut pas se taire sur ce qu'il vient de casser. ⚠️ Chaque phrase garde **sa** couleur : une teinte unique pour tout le bloc peignait en rouge « la grille a exactement autant de cases que de cartes », qui est pourtant une bonne nouvelle |
| 2026-09-05 | ⚠️ **« Suivant » regarde tout le parcours, pas seulement la partie affichée.** Une partie déjà validée qui casse : la grille agrandie déborde des pages, une carte de plus fait sauter le compte, bloque le bouton **où qu'on soit**, et sa croix rouge dans la colonne dit laquelle. On revenait sinon en arrière, on cassait quelque chose, on repartait par un onglet plus loin, et l'on quittait l'étape avec une mise en page impossible. Les parties **pas encore validées** ne comptent pas : au premier passage la grille par défaut ne tient presque jamais, et les exiger fermerait le chemin qui mène justement à l'onglet où la corriger |
| 2026-09-05 | **« Suivant » porte une aura de son état** : verte quand il est prêt, rouge et **plus discrète** quand il manque quelque chose. Une aura et non un fond coloré : le bouton garde l'apparence d'un bouton, et c'est autour de lui que se lit l'état. Qt ne connaissant pas `box-shadow`, c'est un `QGraphicsDropShadowEffect` sans décalage, et la barre du bas réserve la place qu'il déborde. ⚠️ **Rien du tout à la dernière étape** : le bouton y est éteint parce qu'il n'y a plus d'écran après, non parce qu'il manque quelque chose, une aura rouge y accuserait un travail qui est fini. Le rouge est moins vif que le vert : il accompagne le premier passage sur chaque écran, et aussi franc que l'invitation à continuer, il donnerait au parcours l'air d'une suite d'erreurs. ⚠️ **Ce qui est peint une fois ne suit pas le mode** : tout ce qui se lit au moment du dessin bascule tout seul, mais une couleur figée dans un effet ou dans une image reste celle du mode d'alors. La fenêtre et l'étape 2 écoutent `PaletteChange` pour refaire l'aura et les pastilles |
| 2026-09-05 | **La couleur d'état d'un onglet passe du texte au cadre.** Un libellé coloré perdait le contraste que le mode lui donne ; le fond et le contour, eux, ne font que teinter le gris de départ, le contour beaucoup (70 %), le fond peu (16 %), et le texte reste noir ou blanc selon le mode. Les onglets **verrouillés** gardent leur gris : leur couleur dirait un état sur lequel on ne peut rien. Une feuille de style ne sachant pas viser une ligne, c'est `TabDelegate` qui peint le cadre, et `::item` ne garde que ses mesures. La sélection n'est plus le bleu de Qt mais le même cadre en plus fort, sinon l'onglet ouvert serait le seul à ne pas montrer son état. Contrastes **calculés** pour les trois états, les deux modes et les deux intensités : à 34 % de teinte, la pastille rouge tombait à 2,6:1 sur son propre fond rouge, sous le seuil de 3:1 des éléments non textuels, la part de l'onglet ouvert est ramenée à 24 %, et celle des autres à 12 %, le contour plein et plus épais disant surtout la sélection. ⚠️ **Découvert en le faisant** : `is_dark()` lisait *sombre* en mode clair sur tout widget dont une feuille de style pose `background: transparent`, Qt lui donne alors un `Window` noir d'alpha nul. Le repli sur la palette de l'application corrige les onglets **et** le trait qui relie le second rang, qui prenait déjà la mauvaise teinte |
| 2026-09-02 | **Les extensions se rangent par série.** « A1 », « A1a » et la promo A sont la **série A** : c'est ainsi qu'on cherche une extension, par série d'abord. La liste plate obligeait à lire chaque nom pour savoir où l'on en était, et il y en aura d'autres lettres. La série se lit dans le nom du dossier, le miroir les nomme `a1-puissance-genetique`, `promo-a-promo-a`, rien d'autre ne la donne, le catalogue ne connaissant que des extensions. Une série se sélectionne comme une extension et **vaut toutes les siennes** : « Inclure l'extension » inclut alors toute la série. Un dossier choisi à la main ne suit aucune convention : il ne rejoint aucun groupe et se pose tel quel |
| 2026-09-02 | **L'onglet des pages ne dit plus la part de papier couverte.** Le message donnait le pourcentage et prévenait que le reste sortirait blanc. Il disait vrai, mais il s'affichait dès qu'on ajoutait une feuille, au moment précis où l'on demande de la place, et il fallait le lire à chaque fois pour n'en rien faire. Ce que la mosaïque couvre se voit sur le dessin, et se règle aux onglets « Grille » |
| 2026-09-02 | ⚠️ **La coupe se dessine en deux tons, et chaque feuille porte son numéro.** Un trait unique la rendait invisible : tiré dans la couleur du texte, il passait en **blanc sur une mosaïque bleu très clair**, et l'on ne voyait plus où le poster se coupe, la seule chose que ce dessin ait à dire de plus qu'une image du résultat. Un trait clair plein de 4 px surmonté d'un pointillé sombre de 2 px est la convention des repères d'imprimerie : l'un des deux ressort quel que soit le fond, dans les deux modes. Le numéro de chaque feuille est celui de son fichier ; il se glisse **dans la marge** du morceau quand il y en a une, et ne prend un fond que sur une feuille pleine à ras bord. Écarte la gouttière, écarter les feuilles à l'écran est plus lisible encore, mais l'aperçu cesserait d'être à l'échelle exacte de l'export. **Découvert en le faisant** : le fil de fer de la vue d'exécution **ignorait les déplacements** de morceaux, et peignait un rectangle de papier blanc en travers de la coupe, la mosaïque n'étant plus d'un seul tenant |
| 2026-09-02 | **Un bouton « Centrer »**, geste inverse du glissement : chaque morceau se pose au milieu de **sa** feuille, dans les deux sens. ⚠️ Les feuilles sans carte sont laissées de côté, la dernière n'en porte souvent aucune, et lui inventer une position la ferait compter parmi les feuilles déplacées. Le bouton s'éteint quand tout est déjà centré, ce qui arrive sans qu'on y touche : sur une feuille remplie à ras bord, le placement par défaut **est** le centre |
| 2026-09-02 | **Le troisième onglet déplace la grille, feuille par feuille.** On garde le clic sur la mosaïque et on tire. ⚠️ **Un morceau ne quitte pas sa feuille** : le poster se coupe entre deux cartes, jamais au milieu d'une, et laisser glisser la mosaïque d'une feuille à l'autre remettrait cette règle en jeu à chaque geste. Chaque feuille porte donc son morceau et le déplace **pour son compte**, borné à ce qui lui reste de libre. Cliquer dans le blanc d'une feuille n'attrape rien : on ne déplace que ce qu'on voit bouger. Toute modification venue des onglets d'avant, taille de grille, format, feuilles, taille de carte, **défait les déplacements** : le morceau de chaque feuille n'a plus la même taille, et la place qu'on lui avait choisie ne veut plus rien dire. Un bouton « Remettre en place » fait la même chose à la demande. ⚠️ **Conséquences sur le calcul** : `column_x` et `row_y` fusionnent en `PosterPlan.card_origin`, la position d'une case dépendant désormais de sa ligne **et** de sa colonne ; la position d'un morceau est bornée des **deux** côtés, à l'écran qui laisse glisser et à l'export qui écrit, un préréglage écrit à la main suffirait sinon à pousser une coupe en pleine carte ; et la marge par défaut se calcule sur ce que la **feuille** loge, non sur ce que la grille compte, sans quoi une grille qui déborde donnait une marge négative à l'export et positive à l'écran, deux dessins du même poster |
| 2026-09-02 | **Les feuilles se posent aussi en lignes**, cinq colonnes et trois lignes au plus, soit quinze feuilles. Un « + » au-dessus du dessin ajoute une ligne comme celui de droite ajoute une colonne, et un « − » se pose à gauche de chaque ligne comme il s'en pose un sous chaque colonne : le même geste sur deux axes. ⚠️ **La règle de la coupe vaut dans les deux sens** : `GridGeometry` porte désormais `rows_per_panel` à côté de `per_panel`, et `PosterPlan.row_y` fait repartir chaque ligne de feuilles de son **bord haut**, comme `column_x` le fait des colonnes. La marge verticale ne se centre donc que sur une **seule** ligne de feuilles ; au-delà elle passe à zéro, faute de quoi elle pousserait la dernière ligne de chaque feuille au-delà de son bord bas, une coupe en pleine carte, la seule chose qu'on ne s'autorise jamais. Les fichiers portent leur place dans le mur (`poster_l2c3sur2x3.png`), les repères de coupe et le chevauchement débordent des quatre côtés, et une ligne de plus **agrandit les cartes** quand la hauteur contraignait. ⚠️ **Corollaire** : `grid_geometry` rend **zéro** carte par feuille quand rien ne tient, au lieu d'un plancher à un, une carte de deux mètres en logeait « une », et `grid_fits` répondait que la grille d'une colonne tenait |
| 2026-08-31 | **Le parcours de l'étape 2 se fait dans l'ordre.** Un onglet ne s'ouvre que lorsque **toutes** les parties d'avant ont été validées au moins une fois par « Suivant » ; les autres sont grisés, inertes au clic, et disent en infobulle ce qui les ouvrira. ⚠️ Sauter d'un clic à l'onglet des écarts sans avoir vu les pages ni la grille, c'est régler la taille des cartes pour un papier qu'on n'a pas choisi : les onglets qui suivent dépendent de ce que ceux d'avant décident, et rien à l'écran ne le disait. Une seule visite validée suffit, **définitivement** : on revient en arrière autant qu'on veut, et changer d'avis ne referme rien, c'est la pastille, non le verrou, qui dit si une partie tient toujours debout. La pastille d'un onglet verrouillé s'estompe : Qt éteint le libellé d'une ligne désactivée, mais pas une icône qu'on dessine soi-même, et elle réclamait l'attention pour une partie sur laquelle on ne peut rien |
| 2026-08-31 | **Electron écarté ; l'application reste en Qt.** Le problème qu'il résout n'existe pas ici, Qt tourne déjà sur les trois systèmes, et celui qui reste, fabriquer le paquet sur chacun, est identique avec lui : une machine par système, notarisation, SmartScreen. Le cœur est du numpy vectorisé : il faudrait ou le réécrire en JavaScript, ou livrer **deux** environnements d'exécution, Chromium et Python. L'export sortirait du navigateur de toute façon, le canvas de Chromium refusant au-delà de ~16 000 px de côté quand un A0 à 600 dpi en fait 19 866. Coût mesuré : 7 900 lignes d'interface et 6 100 lignes de tests à refaire, cinq widgets dessinés au `QPainter` compris, pour revenir au même endroit et sans gain de poids, le `.app` fait déjà 118 Mo. Tauri tombe sous les mêmes objections : il change le navigateur embarqué, pas la place de Python. **Rouvrir la question demanderait que le but change**, composer la mosaïque dans un navigateur, sans installation, partageable par un lien |
| 2026-08-30 | ⚠️ **Une feuille se définit par ses deux côtés ; le nom en découle.** Sept feuilles ont un nom, toutes ont deux côtés : `Session.paper_size_mm`, toujours en portrait, devient la vérité, et `paper` le nom qui lui correspond, vide s'il n'y en a aucun. Les deux ne peuvent pas diverger, `set_layout` recalculant toujours l'un depuis l'autre ; un nom inconnu venu d'un préréglage écrit à la main ne laisse plus ni le nom ni des dimensions fausses, et la correction ne dépend plus de l'écran, qui pouvait n'avoir jamais été ouvert. `PosterSettings` et les préréglages portent la taille en plus du nom, sans quoi une feuille hors catalogue s'imprimait en A2. Écarte l'idée d'un format nommé comme seule définition |
| 2026-08-30 | **L'onglet des pages se coupe en deux, et ne montre plus la mosaïque.** À gauche, « Format de la feuille » : trois grands champs, le format nommé, en liste et sans flèches puisque les valeurs ne se suivent pas, puis la largeur et la hauteur **en centimètres**, ce qu'on lit sur une rame de papier. Les deux dimensions sont celles de la feuille **telle qu'elle s'imprime** : la case « Paysage » échange les deux nombres sous les yeux, sans que « A4 paysage » cesse d'être un A4. À droite, une phrase, et rien d'autre. ⚠️ La mosaïque n'y est plus dessinée : cet onglet ne décide que du papier, et une grille posée dessus se lisait comme un aperçu du résultat alors qu'elle n'était réglée nulle part encore. **Conséquence** : le résumé ne chiffre plus que la surface, les cartes ne se règlent pas ici, ne s'y voient plus, et un format sans nom y laissait un trou |
| 2026-08-30 | **Le second rang se retire par la gauche, et un trait l'y rattache.** Trois onglets décalés se lisent comme trois onglets décalés : un trait unique qui les longe dit qu'ils sortent tous du même. Le retrait est **géométrique**, un délégué rogne le rectangle avant de le confier au style, et non quatre espaces dans le libellé, qui décalaient le texte sans décaler l'onglet. Le bord **droit** reste aligné sur les primaires : décalé des deux côtés, le second rang aurait flotté au milieu de la colonne sans se rattacher à rien. Le clic porte toujours sur la ligne entière, retrait compris, viser à côté de l'onglet ne doit pas rester sans effet. Replié, le trait disparaît avec ce qu'il reliait |
| 2026-08-30 | ⚠️ **La finesse d'impression se choisit à l'export, et nulle part ailleurs.** Elle était demandée à l'étape 2 depuis le 2026-08-16 : elle n'y change **rien de visible**, tout s'y mesure désormais en millimètres, et il fallait trancher une question d'impression avant même d'avoir posé la mosaïque. Elle passe au dialogue d'export, à côté du nombre de mégapixels et du plafond utile qu'elle décide, et son choix est **écrit dans la session** pour que les aperçus arrondissent leurs pixels comme le fichier et qu'un préréglage le retrouve. **Conséquence** : l'onglet des pages ne parle plus en pixels, cartes et mosaïque en millimètres, et l'avertissement de mégapixels le quitte, l'export le portant déjà |
| 2026-08-30 | **L'intitulé « Grille » plie ses trois onglets**, en accordéon. Muet, il passait pour un onglet en panne : il est cliquable sans être sélectionnable, n'ayant aucun contenu à montrer. ⚠️ Replier depuis l'un des trois **ramène aux pages**, garder affiché un onglet dont la ligne vient d'être cachée laisserait un écran que plus aucune sélection ne désigne, et un « Suivant » qui avance depuis un endroit invisible. Replié, il porte la pastille d'état de ses trois onglets, et « Suivant » le déplie de lui-même |
| 2026-08-30 | **La largeur d'une carte et l'écart entre cartes se posent en grand**, comme les dimensions de la grille : ce sont deux réglages du même ordre, ce qu'on met dans la case, après la taille de la grille, et deux `QDoubleSpinBox` de vingt pixels les faisaient passer pour des détails de formulaire. `BigSpin` se dédouble en un `BigFloatSpin` qui relit lui-même son nombre : un `QDoubleValidator` suit la langue du système et refuserait le point décimal sur une machine française. Le bouton « taille d'une vraie carte » passe **sous** le champ qu'il remplit, se lisant comme une de ses valeurs possibles |
| 2026-08-30 | **La liste des grilles qui tiendraient monte en haut, et ne se referme plus.** Elle s'effaçait dès que la grille tenait, c'est-à-dire juste après le double-clic qui l'appliquait : comparer deux propositions demandait de la rouvrir entre chacune. Elle reste ouverte, et le bouton reste actif même quand la grille tient, on peut vouloir en essayer une autre. Elle n'apparaît toutefois qu'au premier clic : vide, elle laissait un rectangle noir sur un quart du panneau. En bas, elle poussait la grille hors de l'écran au moment précis où l'on voulait la regarder changer. Quand aucune forme ne tient, une carte de 2 000 mm sur un A5, elle le dit au lieu d'ouvrir un cadre vide. ⚠️ **Les écarts entrent enfin dans la taille annoncée de la mosaïque** : omis, ils ne se voyaient pas tant que le chiffre était en pixels ; en millimètres, c'est une dimension qu'on mesure à la règle sur le poster |
| 2026-08-30 | **L'étape 2 suit l'ordre des décisions** : d'abord les **Pages**, format, orientation, nombre de feuilles, finesse, puis la famille **Grille**, dont l'intitulé n'est pas cliquable et coiffe trois onglets de second rang : la taille et les cases vides, la taille des cartes et leurs écarts, l'emplacement. L'algorithme reste l'étape 3. Tous les onglets de la famille ont la **même présentation** : les réglages en haut, les pages avec la mosaïque au milieu, carte étalon comprise, les messages en bas. La bascule « montrer la mosaïque » disparaît : elle est montrée partout. Les cases vides se posent désormais **dans les pages**, au clic et au glissement, et seul l'onglet des tailles l'autorise, ailleurs, un clic qui creuse la mosaïque serait une surprise |
| 2026-08-30 | **La taille des cartes et l'écart qui les sépare deviennent réglables**, tous deux en millimètres, la même unité que la carte et la feuille, seule mesurable sur le poster imprimé. La taille reste **automatique** tant qu'on n'y touche pas : la plus grande qui fasse tenir la grille, recalculée à chaque changement. La fixer inverse le rapport, et c'est à la grille de s'adapter : l'écran le refuse en attendant, chiffre ce qui tiendrait, et propose deux gestes, la taille d'une vraie carte (63 mm), et la liste des **grilles qui tiendraient**, classées par nombre de cartes placées puis par écart à la grille actuelle |
| 2026-08-30 | ⚠️ **Une coupe tombe toujours entre deux cartes, c'est la carte qui se plie à la feuille.** La règle avait été relâchée le matin même ; elle revient, mais autrement. On exigeait que le nombre de colonnes se divise par le nombre de feuilles, ce qui interdisait des grilles parfaitement bonnes pour une raison qui n'était pas la leur. `panel_card_size` fixe désormais un nombre **entier** de cartes par feuille, et `PosterPlan.column_x` fait **repartir chaque feuille de son propre bord** : la coupe tombe entre deux cartes par construction, quel que soit le nombre de colonnes. Le reste de feuille, moins d'une carte, sort blanc et disparaît au raboutage, les repères de coupe étant là pour le rogner. Ajouter une feuille agrandit donc les cartes quand la largeur contraignait (42 → 74 → 99 px mesurés) |
| 2026-08-30 | **Les aperçus calculent à la résolution de la session**, jamais à 72 dpi. Les arrondis en pixels ne donnaient pas le même nombre de cartes par feuille, **49 161 combinaisons en désaccord** sur les sept formats, et l'on jugeait la mise en page sur un dessin qui n'était pas celui du poster |
| 2026-08-30 | **Cinq feuilles au plus** (six auparavant) : cinq A2 font déjà deux mètres de large. **L'aperçu de la mosaïque est décoché d'office**, c'est une idée de ce que ça donnerait, pas la décision de l'onglet, et **les cases vides s'y voient**, comme partout ailleurs : sans elles, la mosaïque dessinée n'était pas celle qu'on venait de composer. **L'orientation passe à l'onglet du format**, dont elle décrit la feuille ; l'onglet suivant ne garde que la finesse d'impression et le récapitulatif |
| 2026-08-30 | ⚠️ **Plusieurs feuilles, c'est une seule surface, et la coupe n'est plus contrainte.** Le calcul découpait la grille feuille par feuille et exigeait que les colonnes s'y divisent, pour que la coupe tombe toujours sur un bord de carte (décision du 2026-08-20, **abandonnée**). Des feuilles côte à côte ne sont qu'une façon d'avoir **plus de place** : la carte se dimensionne sur la surface entière, la coupe tombe où elle tombe, c'est du papier qu'on raboute, et le chevauchement et les repères de coupe existent pour ça. `suggest_grids` perd son paramètre `panels` |
| 2026-08-30 | **La mosaïque est calée contre le bord gauche**, non centrée : la place en trop est ce qu'apporte la feuille suivante, elle doit se voir d'un bloc, du côté où l'on ajoutera la prochaine. Répartie de part et d'autre, elle donnait deux demi-marges qui ne disaient rien. La marge verticale ne dépend d'aucune feuille et reste centrée. L'onglet du format ne décide donc que de la **taille du papier et du nombre de feuilles** ; la façon dont la grille s'y installe, marges, centrage, viendra à un onglet suivant |
| 2026-08-30 | **L'avertissement de couverture ne juge plus.** Il conseillait d'allonger la grille pour mieux remplir : depuis qu'ajouter une feuille veut dire « avoir plus de place », ce blanc est l'état normal, et l'onglet précédent l'annonce comme tel. Deux écrans disaient le contraire du même blanc, et le conseil poussait à défaire ce que le « + » venait de faire. On donne le chiffre et ce qu'il coûte à l'impression, en ambre et non en rouge : ce sont des mises en page valides |
| 2026-08-29 | **Les feuilles s'ajoutent et se retirent depuis l'aperçu** : un « + » à droite de la page, un « − » sous chaque feuille, la même grammaire que l'éditeur de liens. L'étalon passe **à gauche**, la droite revenant au bouton d'ajout : il y aurait été poussé plus loin à chaque clic. Les « − » entrent dans l'écart existant entre la feuille et sa cote, qui n'est pas agrandi : l'élargir éloignerait la cote de ce qu'elle mesure pour loger un bouton qu'on ne regarde pas. La cote de largeur reste **unique et globale**, quel que soit le nombre de feuilles : c'est la largeur du poster qu'on lit, pas celle d'un morceau. ⚠️ Une grille que le nombre de feuilles ne divise pas **bloque les deux onglets** qui règlent ce nombre : la faute passait ou bloquait selon l'endroit où elle était commise, et l'on pouvait quitter l'étape avec une coupe en pleine carte |
| 2026-08-29 | **Les parties de l'étape 2 deviennent de gros onglets.** Des lignes de liste de dix-huit pixels, collées les unes aux autres, se lisaient comme un contenu à faire défiler et non comme une navigation : elles prennent la taille d'un bouton, avec fond, bordure et de l'air entre elles. Il n'y en aura jamais plus de cinq ou six |
| 2026-08-29 | **La mosaïque se pose sur la feuille**, sur une bascule, pour voir ce qu'elle laisse de marge. Un avertissement l'accompagne : l'ajustement montré n'est pas définitif, l'orientation et le nombre de panneaux se règlent à l'onglet suivant et les dimensions restent modifiables au premier. Les cartes y sont dessinées toutes pareilles, ce panneau répond à « combien de papier reste autour », et y marquer les cases vides empiéterait sur l'onglet des dimensions |
| 2026-08-29 | **La colonne de l'étalon est large du plus large de ses deux contenus.** L'étiquette était centrée sur la seule carte : dès qu'un grand format la réduisait, le texte débordait des deux côtés et passait sous la feuille. La largeur de la colonne n'étant pas connue d'avance, l'échelle se résout dans les deux cas et garde le plus petit facteur. ⚠️ La feuille est **calée**, non centrée dans le cadre entier : centrée, la moitié de la réserve partait vers le haut où elle ne sert à rien, et il ne restait que 37 px sous la feuille pour une cote qui en réclame 42 |
| 2026-08-29 | **Les cases vides se dessinent pleines et rouges**, et non plus seulement cernées : un contour rouge sur fond blanc se perdait au milieu des cartes dès que la grille passait la centaine de cases. ⚠️ **Conséquence** : le trait de coupe entre panneaux portait presque le même rouge, huit d'écart sur 765, là où une case vide et une carte en ont 315, et passait pour une colonne de trous. Il devient un gris sombre tiré, convention des traits de coupe. La ligne d'état passe de 9 à 12 points et met son décompte en gras : c'est le verdict de l'onglet, il doit se lire depuis l'autre bout de l'écran |
| 2026-08-29 | **Les deux dimensions se posent en grand.** Un compteur par dimension, côte à côte : intitulé, flèche haut, nombre, flèche bas, les flèches aussi larges que le nombre. Une paire de `QSpinBox` de vingt pixels ne disait pas que c'était **la** décision de l'onglet. Le nombre reste saisissable, passer de 4 à 21 à la flèche demanderait dix-sept clics. Les propositions perdent leur cadre et leur titre : cinq lignes qui se lisent seules n'avaient pas besoin d'un intitulé, d'une bordure et de douze pixels de marge, et la place gagnée va en largeur |
| 2026-08-29 | **Les cases vides se posent aussi au glissement.** Ce que le geste pose est décidé par sa **première** case : basculer case par case ferait clignoter tout ce sur quoi on repasse, un aller-retour du curseur défaisant ce que l'aller vient de poser. Le quota **borne** la pose sans rien chasser, évincer les plus anciennes ferait courir les trous derrière le curseur. Un geste d'une seule case reste un clic, avec son éviction : c'est ainsi qu'on déplace un trou sur une grille déjà complète. Bouton gauche seul |
| 2026-08-29 | **Onglet 2 : le format montré plutôt que nommé.** La feuille à l'échelle, cotée en centimètres par des flèches, et **une carte Pokémon à ses dimensions réelles posée à côté**, au même rapport. Un rectangle seul n'a pas d'échelle : sur un écran, un A6 et un A0 sont le même dessin. L'étalon est le seul des deux objets qu'on ait déjà tenu en main |
| 2026-08-29 | **Les grilles proposées ne sont plus carrées, et il y en a dix.** Le format cessait d'être un filtre à 5 % pour devenir un simple départage : une carte fait 0,725 de rapport, une feuille A 0,707, si bien que la grille idéale avait toujours autant de lignes que de colonnes à 2,5 % près, et que **seuls des carrés étaient proposés**. Vingt cartes n'avaient alors aucune grille de vingt cases, on offrait 4×4 en en abandonnant quatre, ou 5×5 en laissant cinq trous, quand 4×5 tombe pile. Ce qui borne la forme est désormais l'écart entre les deux côtés, **trois cases au plus** : au-delà la mosaïque devient une bande. ⚠️ **Conséquence sur plusieurs panneaux** : une feuille double est 1,41 fois plus large que haute et aucune grille quasi carrée ne la suit, mesuré, 441 cartes en 20×23 sur deux A4 ne couvrent que 43,9 % du papier contre 96,9 % pour un 30×15. L'écran le dit désormais en clair sous les 75 % de couverture, la grille restant valide et modifiable à la main |
| 2026-08-29 | **La grille de l'étape 2 se propose toute seule au premier passage**, ajustée au nombre de cartes retenues. Elle se calcule à l'entrée sur l'écran et non au chargement : le nombre retenu n'est arrêté qu'une fois l'étape 1 quittée. ⚠️ **On écarte les grilles qui perdent des cartes**, même mieux classées : sur A4 seules des grilles presque carrées passent le seuil de 5 %, et 20 cartes n'ont pas de grille de 20 cases admissible, la plus proche, 4×4, en abandonnerait quatre en silence juste après l'écran où on vient de les choisir une par une. On prend 5×5. Tout choix explicite, à la main, par suggestion ou par préréglage, désarme l'ajustement définitivement ; un nouveau jeu de cartes le réarme |
| 2026-08-29 | **Cliquer une carte ne laisse plus de surlignage bleu.** La sélection de la galerie n'est qu'un outil de passage, désigner un lot avant de le basculer, pas un état à montrer : posée, elle recouvrait le seul signal qui compte, l'inclusion dite par l'opacité. Le rectangle de sélection garde le sien, `clicked` ne partant pas sur un glissé |
| 2026-08-29 | **Un bouton « Inverser »**, de même portée que ses deux voisins : les cartes affichées changent de camp. Il passe par `Session.invert_excluded` et non par deux `set_excluded`, celui-ci ne prévient que si le **nombre** d'exclues a changé, et une inversion peut le laisser identique |
| 2026-08-29 | **Recherche par nom dans la galerie de l'étape 1.** Un champ au-dessus de la galerie filtre sur le nom de fichier, sans casse ni accents, les noms sont normalisés par `artwork.slug()`, ce qu'on tape ne l'est pas. Le nom porte le code d'extension en préfixe, donc `a3-` et `dracaufeu` marchent tous deux. Le filtre se **cumule** avec la sélection de dossier au lieu de la remplacer : chercher un nom à l'intérieur d'une extension est le geste attendu. Coût mesuré : 3 à 4 ms par frappe sur 441 cartes, donc pas d'anti-rebond |
| 2026-08-29 | **« Tout inclure » et « Tout exclure » portent sur ce que la galerie affiche**, filtres compris, et non plus sur tout le jeu chargé. C'est ce que leur position sur la galerie laisse entendre, et le seul geste de masse à portée quand une recherche a réduit l'affichage. Mesuré avant correction : chercher « dracaufeu » puis cliquer « Tout exclure » excluait les 40 cartes au lieu des 10 affichées, effaçant la sélection entière sans confirmation. Le libellé se chiffre dès qu'un filtre est actif, « Exclure les 10 affichées », pour qu'on ne les lise plus comme globaux. Écarte le geste « tout exclure sauf ce que je regarde », qui n'a plus de bouton dédié |
| 2026-08-29 | **Le curseur en main sur tout bouton actif**, retiré dès qu'il est inerte. Un signal que la feuille de style ne sait pas donner, Qt n'admet pas de propriété `cursor`, posé par un filtre à l'échelle de l'application, les boutons étant trop nombreux pour être marqués un par un |
| 2026-08-29 | **La lignée d'Arcko est un lien fourni d'office**, en colonne 1×3 : Méga-Jungko-ex en haut, Massko au milieu, Arcko en bas, la plus évoluée domine, comme sur un arbre généalogique. Les liens par défaut portent désormais leur forme, et un lien dont une seule carte manque est écarté en entier : un rectangle plein n'a pas de version amputée |
| 2026-08-29 | **Deux palettes, cinq rôles.** Qt adapte déjà `Window`, `Text` et `Base` au mode du système ; il lui manque une notion d'avertissement et d'erreur. Les six couleurs codées en dur, choisies pour un fond clair, deviennent des rôles déclinés en clair et en sombre, `ui/theme.py`. Les widgets portent une propriété `role`, une feuille de style **globale** les colore, et une bascule du système la repose. Le mode se déduit de la clarté de `palette(Window)` et non de `colorScheme()`, qui rend `Unknown` sans thème de plateforme. Contrastes **vérifiés par calcul** : 4,5:1 pour un texte, 3:1 pour un trait |
| 2026-08-27 | **Le lien se compose dans une grille, au glisser-déposer.** Deux panneaux : le rectangle à gauche, les cartes à droite, filtrables par nom et par extension. La grille part d'une case et grandit par ses bords, un « + » au-dessus et à droite, un « − » en regard de chaque rangée et colonne dès qu'il y en a plus d'une. On ne valide qu'un rectangle **plein**. Double-clic pour vider une case : une croix par-dessus mangerait l'illustration |
| 2026-08-27 | **Les liens deviennent des rectangles pleins, 3×3 au maximum.** Un seul concept remplace horizontal, vertical et groupe : une ligne de 3 est un 1×3, une colonne un 3×1. Jamais de forme trouée ni de rectangle incomplet. Mesuré sur la grille 21×21 : un 3×3 a 361 ancrages contre 399 pour la barre actuelle, l'optimiseur ne voit pas la différence, un 9×9 n'en aurait eu 169, pour 18 % du poster figé d'un coup |
| 2026-08-27 | **Une carte liée ne peut pas être figée**, et réciproquement. Les deux mécanismes sont disjoints. La règle inverse : figer une carte immobilise tout son rectangle, qui ne se déplace que d'un tenant, était logique mais illisible : huit cartes cessent de bouger sans raison visible. Écarte le placement d'un bloc à des coordonnées choisies |
| 2026-08-27 | **L'application obtient les cartes elle-même.** L'étape 1 s'ouvre sur deux boutons : télécharger, ou désigner un dossier, le dossier retenu est mémorisé, et « Mettre à jour le catalogue » relit `cards.json` au miroir. Une installation neuve n'avait jusque-là aucun moyen d'obtenir d'images |
| 2026-08-27 | **Les écarts de format sont dits à l'écran** et non imprimés : depuis un `.app`, la sortie standard ne va nulle part, et une carte hors format est étirée, ce qui fausse les couleurs de bord dont l'assemblage se sert |
| 2026-08-27 | **Le miroir est la seule provenance.** Tout ce qui désignait un site tiers, scripts d'acquisition, adresses au manifeste, notes de source, est retiré du code, du catalogue et de l'historique. `cards.json` passe en version 4 : il ne dit plus que ce que le miroir contient |
| 2026-08-24 | **Stockage en WebP qualité 80** : 56,3 Mo contre 541 Mo pour les sources PNG. Écart médian de 0,45 niveau sur 255 sur la moyenne RGB d'un bord, sous l'erreur des vignettes à 25 % déjà acceptée. Différences montrées et validées à l'œil |
| 2026-08-22 | Sélection reconstituée par règle : trois raretés étoilées, hors illustrateur `PLANETA*` (rendus 3D), hors Dresseur sauf en Three Star. Reproduit la sélection existante sur **12 extensions sur 12** |
| 2026-08-22 | Français avec repli anglais ; l'image dépendant de la langue, le manifeste note celle retenue par carte pour ne retélécharger que les cartes concernées quand le français se complétera |
| 2026-08-20 | Prolonger **poursuit la timeline** ; repartir d'un cliché **tronque** ce qui suit. Une timeline non vide passée à `optimize_grid` signifie « reprise » et reporte les compteurs |
