# Goodfolks Industries

> *so much better together*

Hub web d'un week-end de jeux et de fête pour **30 joueurs répartis en 5 équipes**.
Chacun détient des **parts** de l'entreprise ; chaque équipe a un **objectif
secret** pour son avenir. On gagne, mise, échange et dépense des parts tout le
week-end — puis **dimanche, le vote tranche** : l'équipe qui récolte le plus de
parts impose sa vision.

Le roleplay reste léger : l'entreprise est un prétexte, et une justification au
système de parts.

- **Hébergement** : GitHub Pages
- **Base de données** : Firebase Firestore (temps réel, SDK compat v9)
- **Pas de build, pas de framework** : HTML / CSS / JS vanilla

---

## Le modèle de jeu

### Une part, deux formes

| | Où | L'app la voit ? | Sert à |
|---|---|---|---|
| **En jetons** | dans la poche | non, jamais | paris, beer pong, casino, deals |
| **En banque** | sur le compte | oui | shop, péages, cagnotte, vote dans l'app |

Le **guichet de l'orga** convertit dans les deux sens. Le jeton circule sans
trace ; la part en banque paie dans l'app. Arbitrer entre les deux est le nerf
du jeu.

### Les équipes

Chaque équipe a un **objectif secret** (visible de ses seuls membres, révélé à
tous au dépouillement), une **couleur**, et une **cagnotte collective**.

La cagnotte se remplit de deux façons : les **versements des membres** — du
poids perso en moins, de la force collective en plus — et les **péages
encaissés** sur ses activités. L'orga peut aussi la créditer après un défi.

### Les dépenses d'équipe : la motion à 5 minutes

Toute dépense sur la cagnotte passe par une **motion**. N'importe quel membre
propose ; les autres ont **5 minutes** pour voter.

> **Le silence vaut accord.** Sans majorité d'opposants à la fin du délai, la
> dépense part. Qui dort laisse décider les autres.

Une seule motion ouverte à la fois par équipe. Le proposant vote « pour »
d'office. À l'expiration, le premier écran qui s'en aperçoit clôt la motion —
`resolveMotion` est idempotent, et `sweepMotions` tourne toutes les 15-20 s sur
chaque appareil connecté.

### Posséder une activité, et la faire payer

Un article du shop marqué **« activité »** s'achète sur la cagnotte et devient
la propriété de l'équipe, qui lui fixe un **tarif d'entrée** et choisit comment
la tenir :

| Mode | Pour quoi | Ce que fait le joueur |
|---|---|---|
| **Paiement libre** | un baby-foot en libre accès | il paie, il joue |
| **Planning** | un tournoi à créneaux | il réserve une place datée |
| **File d'attente** | un casino ouvert 21h–2h | il prend un ticket et attend |

**Payer, c'est s'inscrire, et ça ne se rembourse pas.** Une place réservée est
une place payée : l'équipe n'a personne à courir après, et un absent a quand
même garni la cagnotte.

La capacité est **réellement atomique** : les places occupées vivent dans un
champ du document d'activité (`counts`), pas dans une requête — une transaction
Firestore sait incrémenter un champ, elle ne sait pas compter des documents.
Deux joueurs sur la dernière place, un seul passe. L'identifiant d'inscription
est déterministe (`activité__joueur__créneau`), ce qui interdit la double
réservation et le spam de file.

#### La validation au démarrage

Une place ne vaut que si on se présente. Sinon un retardataire bloque quinze
personnes derrière lui.

Quand le tour arrive — l'heure du créneau, ou la tête de file — l'inscription
doit être **démarrée**, par le joueur (« Je suis là ») ou par un membre de
l'équipe qui tient l'activité. Un compte à rebours s'affiche des deux côtés.

> Passé le **délai de grâce** (10 min par défaut, réglable par activité), la
> place **se périme toute seule** et la file avance. Les parts restent acquises
> à l'équipe : c'est le prix de l'absence.

`sweepSignups()` tourne toutes les 15-20 s sur chaque écran ouvert : il amorce
le chrono des nouvelles têtes de file et périme ce qui a dépassé. Comme
`resolveMotion`, chaque écriture est gardée par une condition, donc la rejouer
ne fait rien.

### Le vote : deux canaux, deux calendriers

Il y a **une urne physique par équipe**, et un vote numérique. Les deux
comptent pareil, mais ils ne s'ouvrent pas au même moment.

| | Quand | Ce qu'on y met |
|---|---|---|
| **Les urnes** | **tout le week-end**, jusqu'au dépouillement | les jetons physiques |
| **L'app** | **dimanche, de 00:00 à 12:00** | les parts en banque |

Les urnes ouvertes en permanence sont le cœur du jeu social : elles
permettent de **prouver une alliance sur-le-champ** — « mets-les dans notre
urne, maintenant ». Une promesse se renie, un jeton déposé non. Le prix à
payer est réel : un jeton dans une urne n'est plus un jeton pour parier.

Côté app, la conversion est **un seul passage, définitif**, avec répartition
libre entre plusieurs équipes. Les parts converties sont **bloquées**
(champ `engaged`) puis **rendues** au dépouillement — voter ne coûte rien.

> **Pourquoi bloquer ?** Sans blocage, on voterait avec 10 parts puis on les
> céderait à quelqu'un qui revoterait avec les mêmes. Le verrou est ce qui
> rend le décompte exact.

**Dimanche midi**, l'orga ferme les urnes, compte chaque tas et le saisit
dans la console. Urnes + app s'additionnent, le résultat tombe, et les cinq
objectifs secrets sont révélés.

---

---

## Mise en route

### 1. Créer le projet Firebase

1. [console.firebase.google.com](https://console.firebase.google.com) → **Ajouter un projet**
2. **Build → Firestore Database → Créer une base** (mode production, région `europe-west`)
3. **⚙ Paramètres du projet → Vos applications → `</>` Application Web** → enregistrer l'app
4. Copier l'objet `firebaseConfig` affiché

### 2. Brancher la config

Dans `common/config.js` : remplacer les `"A_REMPLACER"` par les valeurs copiées,
et changer `GPC_ADMIN_CODE` (le code d'accès à la console orga).

### 3. Publier les règles de sécurité

Console Firebase → **Firestore Database → Règles** → coller `firestore.rules` → **Publier**.

> ⚠️ **À republier chaque fois qu'une collection est ajoutée** : la règle
> fourre-tout en fin de fichier refuse tout ce qui n'est pas listé.

### 4. Activer GitHub Pages

Repo → **Settings → Pages** → Source `Deploy from a branch`, branche `main` (la prod ; on travaille sur `dev` et on la fusionne dans `main` pour publier), dossier `/ (root)`.
Site en ligne sur `https://jobakledev.github.io/GoodFolksIndustries/`.

### 5. Créer les équipes, puis les joueurs

**D'abord les 5 équipes** (onglet Équipes) : nom, couleur, devise publique, et
surtout l'**objectif secret**. Elles deviennent automatiquement les options du
vote et les urnes du dimanche.

**Ensuite les 30 joueurs** (onglet Joueurs → Création en série) :

```
Camille Dubreuil;Les Continuateurs
Anaïs Berger;Les Continuateurs;4821
Victor Pann;Les Bâtisseurs;;18
```

Format : `Nom` · `Nom;équipe` · `Nom;équipe;code` · `Nom;équipe;code;parts`.
L'équipe est reconnue par son nom. Code vide = tiré au hasard. Parts vides =
dotation par défaut.

La page affiche le **tableau des codes à distribuer**, et le bouton **🖨 Codes**
en ouvre une version imprimable pour les badges.

### 6. Accès orga aux inscriptions (une fois)

Les inscriptions sont protégées par Firebase Auth (voir *Les inscriptions*).

1. **Authentication → Sign-in method → Google → Activer**
2. **Authentication → Settings → Authorized domains** → ajouter `jobakledev.github.io`
3. Republier `firestore.rules` (étape 3)
4. Ouvrir l'onglet **Inscriptions** de la console, **se connecter avec Google**,
   copier l'**uid** affiché, puis dans Firestore créer la collection `orga`
   avec un document dont l'**ID est cet uid** (un champ quelconque, ex. `nom`).
   Recharger : l'onglet est débloqué.

### Déployer une correction (cache)

Les pages référencent leurs assets avec une empreinte de contenu
(`common/app.js?v=0d36190c`). **Avant chaque commit qui touche un .js, un
.css ou une image** :

```
node bump-cache.js
```

Le script recalcule les empreintes et réécrit les `.html`. Un fichier
inchangé garde son URL — donc le cache continue de servir, et c'est tant
mieux. Un fichier modifié change d'URL, et le navigateur le redemande.

Sans ça, un joueur peut rester bloqué tout le week-end sur une version
périmée, sans aucun moyen de forcer le rechargement depuis son téléphone.

`node bump-cache.js --check` ne modifie rien et sort en code 1 s'il reste
des versions périmées — pratique en hook de pré-commit.

---

## Les pages

| Fichier | Qui | Quoi |
|---|---|---|
| `index.html` | joueurs | Accueil + connexion (nom + code), lien « S'inscrire au week-end » |
| `inscription.html` | public | Formulaire d'inscription au week-end (sans compte) |
| `perso.html` | joueurs | Le hub, 6 onglets en bas d'écran |
| `admin.html` | orga | Guichet, équipes, joueurs, shop, commandes, fil, vote, carte, inscriptions, réglages |

**Onglets joueur** : **Parts** (solde, guichet, cessions, relevé) · **Équipe**
(objectif secret, cagnotte, motions, activités, classement) · **Shop** (perso,
équipe, péages) · **Fil** (programme + journal officiel) · **Vote** · **Infos**
(plan, classement, règles).

Tout est en temps réel : une prime accordée depuis la console apparaît sur le
téléphone du joueur sans rechargement.

---

## Les inscriptions

`inscription.html` est public : on s'inscrit au week-end sans compte, depuis
un téléphone. Côté orga, l'onglet **Inscriptions** de la console liste et gère
les réponses.

**Prix.** Menu (Vegan / Végétarien / Viande) et boissons (Sans alcool /
Bière & vin / Bière, vin & alcool fort) sont choisis séparément :
`prix = prix du menu + supplément boissons`. Défauts 40 / 45 / 50 € et
−5 / +0 / +10 € : les softs seuls coûtent moins cher (un supplément négatif
est une réduction ; la console refuse une combinaison sous 0 €). Bière & vin
et alcool fort redonnent les anciens packs du classeur. Tout est réglable dans
l'onglet (doc `/config/inscription`) ; les **identifiants** des menus et
boissons restent fixes (règles Firestore et export s'y appuient).

**Ordre du formulaire.** Toi → Présence → Ton menu (avec le sandwich) →
Boissons → Récapitulatif.

**Champs libres.** En plus des allergies : « Tes attentes pour ce week-end »
(`expectations`). Sous les boissons, « Ma préférence à moi », un champ par
type de boisson compris dans le niveau choisi (`DRINK_TYPES`) : Softs
(`drinkSoft`, toujours), Bière & vin (`drinkMid`, à partir de « Bière & vin »),
Alcool fort (`drinkHard`, avec l'alcool fort). Un champ masqué part vide. Le
pseudo est présenté comme l'identifiant de connexion au jeu (sans pseudo :
« Prénom Nom »).

**Présence.** Une ligne par jour (`DAYS` dans `common/inscription.js`) : ses
repas puis sa nuit, tout coché par défaut. Sur téléphone, les cases tiennent
sur une ligne et une case décochée est barrée.

**Repas.** Base vegan commune, protéines animales servies à part. Le sandwich
du samedi midi est une section du panneau « Ton menu » : elle n'apparaît
qu'une fois le menu choisi, et seulement si on est là samedi midi. Elle est
filtrée selon l'ordre Vegan < Végétarien < Viande (un menu donne droit aux
sandwiches de rang inférieur ou égal). Format des sandwiches dans les
réglages, un par ligne : `Nom;régime;description`.

**Console.**

- compteurs, **statut** (Intéressé / Inscrit / Confirmé / Annulé) ;
- prix « actuel » affiché à côté du prix envoyé si les réglages ont changé
  depuis l'inscription ;
- **export CSV** et **création des joueurs**.

**Export vers le classeur** `Goodfolks_Orga_WE.xlsx`, onglet Participants :
CSV UTF-8 avec BOM, séparateur `;`, colonnes **A → AC** dans l'ordre du
classeur, puis **AD** Boissons, **AE** Inscrit le, **AF → AH** Préf. softs,
bière & vin, alcool fort, et **AI** Attentes. Les colonnes **S, U et
V → AC** sont laissées vides (formules et saisies du classeur). Les
inscriptions annulées sont exclues.

> ⚠️ Coller les lignes dans le classeur **sans écraser les formules** des
> colonnes V, X, Y et AC : coller par blocs A→U, ou recopier ces formules vers
> le bas.

Un texte commençant par `=` `+` `-` `@` reçoit une apostrophe pour ne pas
devenir une formule (les téléphones en `+33` aussi).

**Création des joueurs.** Même chemin que la création en série : code tiré au
hasard, dotation `startShares` émise (l'invariant comptable est respecté). Nom =
pseudo, sinon « Prénom Nom » ; un nom déjà pris est refusé. Le `playerId` est
rattaché à l'inscription. **Téléphone et email ne sont jamais copiés dans
`/players`.**

---

## Le guichet, en pratique

Avec 30 personnes, la file est le goulot. Deux chemins :

1. **Le joueur pose sa demande** depuis son téléphone (Parts → Guichet) :
   « retirer 12 jetons ». Elle apparaît dans la file de la console avec son
   solde. Tu comptes, tu cliques une fois. Une seule demande en attente par
   joueur.
2. **Conversion directe** : pour qui arrive sans avoir rien posé.

Le compteur rouge sur l'onglet **Guichet** indique le nombre de personnes en
attente.

---

## Les leviers de l'orga

Onglet **Guichet**, le raccourci que tu utiliseras cent fois : **Primes &
pénalités** — un joueur, un montant, un motif, et ➕ Donner / ➖ Reprendre. C'est
par là que passent les gains de beer pong, de casino, de défis et les gages.

| Où | Action | Effet sur le capital |
|---|---|---|
| Réglages | **Émettre vers la trésorerie** | **augmente** — ta réserve de fondateur |
| Guichet | **Donner / Reprendre** | inchangé — circule entre trésorerie et joueurs |
| Joueurs | **＋ Émettre** sur un joueur | **augmente** — crée des parts, dilue les autres |
| Équipes | **Créditer la cagnotte** | inchangé — prend dans la trésorerie |

En tant que fondateur, tu contrôles la **trésorerie de la direction** : une part
du capital qui ne vote pas, et d'où sort tout ce que tu distribues. Émets-en une
bonne réserve avant le début du week-end.

---

## Le dimanche, côté console

Les urnes n'ont besoin de personne : elles tournent depuis le premier soir.
Ce qui suit ne pilote que le **vote numérique** et le dépouillement.

Onglet **Vote** :

1. Rédiger la **question** et les précisions. **Les options sont les équipes** —
   inutile de les saisir, elles sont reprises automatiquement, une urne chacune.
2. Fixer l'**ouverture** (dimanche 00:00) et le **dépouillement** (dimanche 12:00).
3. **📢 Annoncer** quand tu veux : la question et les équipes en lice deviennent
   visibles. Plus tu annonces tôt, plus les urnes se remplissent tôt.
4. **▶ Ouvrir** le vote numérique à minuit.
5. Dimanche midi : ouvrir les urnes, compter, et **saisir chaque total** dans
   « Comptage des urnes ».
6. **◻ Clore et dépouiller** : additionne urnes + voix de l'app, publie le
   résultat, **révèle les objectifs secrets** des 5 équipes, et rend les parts
   engagées.

Pendant la nuit de vote, la console affiche le **décompte provisoire de la
part numérique** (vue orga uniquement) et la **liste de ceux qui ne sont pas
encore passés par l'app**, triés par parts en banque. Les urnes, elles, ne
disent rien avant que tu les ouvres.

Si tu dépouilles sans avoir saisi toutes les urnes, l'app te prévient et compte
les manquantes à zéro. Un scrutin clos **ne se réouvre pas** (les parts ont été
rendues) : passer par la remise à zéro.

Pense à rappeler aux joueurs que pour convertir en voix des parts qui dorment
**en jetons**, il faut passer au guichet **avant minuit** — ou les mettre
directement dans une urne.

---

## Charte graphique

Tout est tiré du logo (`img/Logo Goodfolks Industries minimaliste.png`), dont
les déclinaisons web sont générées dans `img/` :

| Couleur | Hex | Usage |
|---|---|---|
| Navy | `#1b3a57` | encre, titres, chiffres, actions irréversibles, parts au vote |
| Pétrole | `#387589` | accent : liens, barres, parts en banque |
| Sauge | `#68876c` | positif, cagnottes, équipe gagnante |
| Ocre | `#b07d2b` | jetons physiques en circulation, vigilance |
| Brique | `#b3503f` | danger, dépassement |

Fond papier `#f4f7f8`, surfaces blanches, filets `#dde7ea`. Typographie :
**Poppins** pour les titres et les chiffres (la géométrie du logotype),
**Inter** pour le texte courant. Les variables vivent en haut de
`common/style.css` — changer la marque, c'est changer ces lignes-là.

Fichiers générés depuis le PNG source (ImageMagick) : `goodfolks-logo.png`
(lockup 760 px, pour l'accueil), `goodfolks-mark.png` (la marque seule, 192 px,
pour les en-têtes), `favicon.png`, `apple-touch-icon.png`.

Chaque équipe a sa propre couleur, choisie à la création : elle teinte son
bandeau, son liseré dans les listes, sa barre au classement et au dépouillement.

---

## Structure

```
bump-cache.js         → anti-cache : ?v=<empreinte> sur les assets locaux
index.html            → accueil + login
inscription.html      → formulaire public d'inscription au week-end
perso.html            → le hub joueur (6 onglets)
admin.html            → console orga (code: config.js)
common/
  config.js           → firebaseConfig + code orga + réglages par défaut
                        (dont GPC_INSCRIPTION_DEFAULTS : menus, boissons, sandwiches)
  inscription.js      → inscriptions : fonctions pures (prix, sandwiches, CSV),
                        testables avec node
  app.js              → session, comptabilité des parts, équipes, motions,
                        activités, scrutin
  style.css           → thème clair tiré du logo, mobile-first
data/
  rules.json          → règles par défaut (surchargées par /config/game.rules)
img/                  → logo source + déclinaisons web
firestore.rules       → règles à publier dans la console Firebase
.nojekyll
```

### Fonctions clés de `common/app.js`

| Fonction | Rôle |
|---|---|
| `login` / `getSession` / `requireSession` | Session `localStorage` ; `?id=` court-circuite (tests) |
| `shareOp(pid, dShares, dTres, entry)` | **Le cœur** : opération atomique compte + trésorerie + grand livre |
| `transferShares(from, to, n, label)` | Cession entre joueurs |
| `withdrawTokens` / `depositTokens` | Guichet : compte ⇄ jetons physiques |
| `issueShares` / `grantShares` / `reclaimShares` | Émission (dilution) / prime / reprise |
| `contributeToPot` / `creditPot` | Versement d'un membre / crédit de l'orga à une cagnotte |
| `proposeSpend` / `voteMotion` / `motionTally` | Motion de dépense d'équipe |
| `resolveMotion` / `sweepMotions` | Clôture à l'expiration, **idempotente** |
| `setActivityFee` / `payToll` | Tarif d'une activité possédée / paiement direct |
| `setActivityConfig` / `addActivitySlot` / `removeActivitySlot` | Mode, capacité, délai de grâce, créneaux |
| `signUpActivity(pid, nom, actId, slotId)` | Réserve **et** paie, capacité atomique |
| `startSignup` / `setSignupStatus` | Valide au démarrage / passé, absent, retiré |
| `sweepSignups()` | Amorce les chronos et périme les places non réclamées |
| `purchase(pid, itemId, qty)` | Achat perso : débite les parts **et** décrémente le stock |
| `castBallot(pid, nom, alloc)` | Convertit des parts en voix, réparties ; un seul passage |
| `setUrn(teamId, n)` | Comptage d'une urne physique, saisi par l'orga |
| `tallyVote()` | Urnes + app, publie le résultat, **puis rend les parts engagées** |
| `releaseEngaged` / `resetVote` | Restitution (idempotente) / remise à zéro du scrutin |
| `held(p)` | Parts détenues : en banque + engagées au vote |
| `num` `parts` `voix` `pctOf` `when` `whenLong` `countdown` `esc` `slugify` `miniMd` `say` | Formatage et garde-fous d'affichage |

Toutes les opérations sur les parts passent par `db.runTransaction` : deux
personnes qui cliquent en même temps ne peuvent ni dupliquer ni perdre de parts.
Chacune écrit une ligne dans `/ledger`, que les règles rendent non
réinscriptible.

### Fonctions clés de `common/inscription.js`

Pures (ni Firestore ni DOM), vérifiables avec `node -e "const I = require('./common/inscription.js'); ..."`.

| Fonction | Rôle |
|---|---|
| `inscriptionConfig(stored, defaults)` | Réglages effectifs : défauts de `config.js` surchargés par `/config/inscription` (libellés, descriptions, prix ; identifiants fixes) |
| `inscriptionPrice(cfg, menuId, drinksId)` | Prix menu + supplément boissons (`null` si un choix manque) |
| `sandwichesFor(cfg, menuId)` / `sandwichAllowed` | Sandwiches permis par un menu (ordre Vegan < Végétarien < Viande) |
| `inscriptionsCsv(list, cfg)` | CSV complet pour le classeur, annulées exclues, plus ancienne en premier (`inscriptionRow` = une ligne, `csvText` = apostrophe anti-formule) |
| `inscriptionPlayerName(ins)` | Nom du joueur créé : pseudo, sinon « Prénom Nom » |

---

## Schéma Firestore

```
/players/{slug}      { pseudo, code, team, shares, engaged, active, createdAt }
                     shares  = parts EN BANQUE (les jetons ne sont pas ici)
                     engaged = parts bloquées au vote, rendues au dépouillement

/teams/{slug}        { name, motto, color, secret, pot, order }
                     secret = l'objectif secret, révélé à tous au dépouillement
                     pot    = la cagnotte collective

/motions/{auto}      { teamId, proposerId, proposerName, label, amount,
                       itemId?, ownable, icon, desc,
                       votes:{playerId:'for'|'against'},
                       status:'open'|'approved'|'rejected'|'failed',
                       createdAt, expiresAt, resolvedAt?, failReason? }

/activities/{auto}   { name, desc, icon, itemId, teamId, fee, revenue, plays,
                       startsAt, endsAt,          ← sa fenêtre dans le Fil
                       mode:'free'|'slots'|'queue', capacity, grace, open,
                       slots:[{ id, startsAt, places }],
                       counts:{ <slotId|__queue__>: nbPlacesPrises } }

/signups/{act__joueur__créneau}
                     { activityId, activityName, teamId, playerId, playerName,
                       slotId, startsAt, fee, ts, readyAt?, startedAt?, closedAt?,
                       status:'waiting'|'playing'|'done'|'noshow'
                              |'expired'|'cancelled' }
                     id déterministe : pas de double réservation

/config/treasury     { issued, circulating, company }
/ledger/{auto}       { type, shares, from, fromName, to, toName, label, ts }
                     type ∈ transfer | withdraw | deposit | issue | grant
                            | reclaim | shop | pot_in | pot_out | toll
                            | vote | release

/requests/{auto}     { playerId, playerName, kind:'withdraw'|'deposit', qty,
                       status:'pending'|'done'|'cancelled', ts }

/vote/current        { question, detail, options:[{id,label,desc}],
                       status:'draft'|'announced'|'open'|'closed',
                       opensAt, closesAt, openedAt, closedAt,
                       voted:{playerId: nbParts},  ← qui et combien, jamais pour qui
                       urns:{teamId: nbJetons},    ← saisi par l'orga
                       results:{ ranked, expressed, voters, voidShares,
                                 winnerId, tie, ts } }
/ballots/{playerId}  { playerId, playerName, alloc:{teamId:nbVoix}, total, ts }

/orders/{auto}       { playerId?, playerName, teamId?, teamName?, itemId,
                       itemName, qty, unitPrice, total,
                       status:'pending'|'delivered', ts }
/shop/catalog        { items:[{ id, name, desc, price, stock?, icon?, img?,
                                scope:'player'|'team', ownable, hidden }] }
/journal/public      { entries:[{ id, title, text, ts }] }
/schedule/data       { items:[{ id, day, time, title, place, desc }] }
/map/data            { pois:[{ id, name, desc, lat, lng }] }
/config/game         { gameName, tagline, unit, units, startShares,
                       registryTop, mapCenter:[lat,lng], mapZoom, rules }

/inscriptions/{auto} { firstName, lastName, pseudo, phone, email, notes,
                       expectations, drinkSoft, drinkMid, drinkHard,
                       menu:'vegan'|'vegetarien'|'viande',
                       drinks:'sans'|'biere_vin'|'fort',
                       meals:{friDinner,satBreakfast,satLunch,satDinner,sunBrunch: bool},
                       nights:{fri,sat: bool}, sandwich, sandwichName,
                       price, status, createdAt, statusAt?, playerId? }
                     status ∈ Intéressé | Inscrit | Confirmé | Annulé
                     (le formulaire public n'écrit que « Inscrit »)
/orga/{uid}          { … }  créé à la main dans la console Firebase, jamais par l'app
/config/inscription  { open, intro, menuNote,
                       menus:[{id,label,desc,price}],
                       drinks:[{id,label,desc,extra}],
                       sandwiches:[{id,name,diet,desc}], updatedAt }
```

### Invariant comptable

```
issued = Σ (shares + engaged)  +  Σ teams.pot  +  circulating  +  company
```

La console l'affiche en permanence sous **« Écart comptable »**. Il doit rester
à `0` : toute autre valeur signale une saisie à la main dans la console
Firebase, ou la suppression d'un joueur / d'une équipe qui détenait des parts.

### Conventions

- **`stock` absent ou `null` = illimité.** Un nombre active le décompte.
- Un article `scope:'team'` ne s'achète **que** par motion sur la cagnotte ;
  `ownable:true` le transforme en activité à péage une fois la motion adoptée.
- Les contreparties `__company__`, `__tokens__`, `__issuance__`, `__urn__` et
  `team:<id>` dans `/ledger` ne sont pas des joueurs.
- Supprimer un joueur ou une équipe ne reprend pas ses parts : **reprends-les
  d'abord** si tu veux garder l'invariant juste.
- API compat v9 : `snap.exists` **sans parenthèses**.

---

## Sécurité : ce que ça garantit, ce que ça ne garantit pas

La connexion est vérifiée **dans le navigateur**, sans Firebase Auth. Firestore
ne sait pas qui écrit, et les règles sont ouvertes. Concrètement : un joueur
curieux qui ouvre la console de son navigateur peut lire les codes des autres,
**lire les objectifs secrets des 5 équipes**, lire les bulletins avant le
dépouillement, et modifier son nombre de parts.

C'est tenable pour un week-end entre gens consentants, à deux conditions :

1. **Aucune donnée personnelle réelle** dans ces documents.
2. **Après le week-end**, repasser les règles en `allow read, write: if false;`
   ou supprimer le projet Firebase.

**Exception : les inscriptions.** Seule donnée protégée par Firebase Auth, et
seule à contenir de **vraies données personnelles** (téléphone, email).

- Création validée par les règles (champs, longueurs, statut `Inscrit`) ;
  lecture et modification réservées aux comptes listés dans `/orga` ;
  `/config/inscription` modifiable par l'orga seule.
- **Aucun uid ni email dans le dépôt** (public) : la liste `/orga` se tient à
  la main dans Firestore.
- À **purger après le week-end** avec le reste.
- Le **prix envoyé** par le participant n'est pas contrôlé par les règles : la
  console affiche le prix recalculé quand il diffère.
- Pas d'anti-spam au-delà de la validation ; **pas de bouton de suppression**
  (passer par « Annulé » ou par la console Firebase).
- Firebase Auth n'est chargé qu'à l'ouverture de l'onglet Inscriptions :
  chargé d'office, il faisait redémarrer les flux Firestore.

Le **grand livre est la garantie pratique** : il n'est pas réinscriptible par
les règles, donc une part qui apparaît sans ligne de mouvement se repère.
L'« écart comptable » de la console sert exactement à ça.

Pour une vraie étanchéité : Firebase Auth anonyme + `uid` dans `/players/{id}` +
Cloud Functions seules habilitées à écrire `shares`, `teams.secret`, `/ledger`
et `/vote`.

---

## Avant le début du jeu — liste de contrôle

**Technique**

- [ ] `common/config.js` rempli (firebaseConfig + code orga changé)
- [ ] `firestore.rules` publié dans la console Firebase
- [ ] **Inscriptions** : config Google faite (étape 6) et uid orga ajouté
- [ ] Une vraie inscription testée depuis un téléphone, sur l'adresse publique
- [ ] Export CSV testé dans le classeur (formules V, X, Y, AC intactes)
- [ ] Inscriptions ouvertes / fermées au bon moment (onglet Inscriptions)
- [ ] `node bump-cache.js` lancé avant le dernier commit — sinon des
      téléphones serviront une version périmée que personne ne pourra vider
- [ ] GitHub Pages actif, site ouvert depuis un téléphone **en 4G**
- [ ] **Réseau vérifié sur place** — à la campagne c'est le vrai risque. Pas de
      réseau, pas de jeu : teste la couverture dans la pièce du guichet et
      prévois un partage de connexion ou un point Wi-Fi de secours
- [ ] Centre de la carte réglé sur l'hébergement, points posés (guichet, salles,
      zones interdites)

**Contenu**

- [ ] Les **5 équipes** créées, avec leur objectif secret rédigé
- [ ] Les **30 joueurs** créés et répartis, codes imprimés sur les badges
- [ ] **Trésorerie de la direction** alimentée — ta réserve de fondateur, tout
      ce que tu distribues en sort
- [ ] Catalogue du shop rempli : articles perso **et** articles d'équipe, dont
      quelques **activités à péage** (c'est le moteur économique du week-end)
- [ ] Testé une file d'attente de bout en bout, **y compris la péremption** :
      prendre un ticket, laisser filer le délai de grâce, vérifier que la place
      saute et que le suivant passe en tête
- [ ] Programme saisi dans l'onglet Fil
- [ ] Question du vote rédigée, horaires d'ouverture et de fermeture saisis
- [ ] Règles relues et adaptées — les passages entre `[crochets]` dans
      `data/rules.json` sont à remplir (mot d'arrêt, pièces interdites, horaires)

**Matériel**

- [ ] **Jetons physiques comptés** : tu ne pourras pas en remettre plus que tu
      n'en as. 30 joueurs × 20 parts = 600 minimum, prévois large
- [ ] **5 urnes** étiquetées aux couleurs des équipes
- [ ] Un deuxième appareil de guichet (tablette ou PC) pour que la file
      n'attende pas sur un seul écran

**Répétition**

- [ ] Un test complet sur un vrai téléphone : connexion → cession → retrait au
      guichet → dépôt → versement à la cagnotte → **motion de dépense et son
      expiration à 5 min** → achat d'une activité → réglage du tarif → paiement
      du péage par un autre joueur
- [ ] Le vote de bout en bout : annonce → ouverture → vote réparti → saisie des
      urnes → dépouillement, en vérifiant que les parts engagées reviennent
- [ ] Testé qu'un **second vote est refusé** (un seul passage)
