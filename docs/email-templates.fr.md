Pour une première prise en main, lire les parties 1 à 4 et 8. Le reste se consulte selon le besoin.

**Tester sans rien installer.** La [démo interactive](solutions/email-templates/demo) a trois parcours, avec de vrais templates et des fiches fictives. A : un template se construit tout seul sous vos yeux (table, champs, relation, condition, tableau) et le résultat se calcule avec le vrai moteur. B : on ouvre le sélecteur depuis la barre de commandes, on choisit un template et on crée le brouillon. C : on ajoute, modifie et retire le bouton.

## 1. Le principe en bref

Email Templates ajoute à Dynamics 365 un éditeur de templates d'e-mail et un sélecteur. Un template est un document (JSON) qui décrit les destinataires, l'objet et le corps d'un message, avec les données de la fiche, des conditions, des tableaux dynamiques et des paramètres saisis par l'utilisateur. Il s'adresse aux équipes qui écrivent souvent les mêmes messages depuis une fiche (contact, compte, opportunité ou toute autre table) et à ceux qui veulent les maintenir sans développement.

Le parcours tient en trois gestes :

1. **Écrire un template** dans l'application Éditeur KSGA : table cible, contenu, conditions, tableaux, paramètres.
2. **Poser un bouton** « Email template » dans la barre de commandes du formulaire de cette table, depuis l'écran Settings.
3. **Choisir et créer** : l'utilisateur ouvre le sélecteur depuis la fiche, choisit un template, renseigne les paramètres, vérifie l'aperçu, puis crée un brouillon d'e-mail.

| Mot | Sens dans ce guide |
| --- | --- |
| Template | Un modèle de message, enregistré dans la table `ksga_emailtemplate` |
| Table cible | La table sur laquelle le template s'applique (contact, compte, opportunité…) |
| Paramètre | Une valeur demandée à l'utilisateur au moment de choisir le template |
| Mode | Ce qui se passe au clic sur un template : créer, vérifier puis créer, vérifier, créer et envoyer |
| Bouton | Une action de barre de commandes qui ouvre le sélecteur sur la fiche affichée |
| Brouillon | L'e-mail créé, dans Dynamics ou dans Outlook, jamais envoyé sans action de l'utilisateur |

**Sécurité.** L'envoi automatique est désactivé par défaut. L'envoi demande une confirmation explicite. Rien n'est envoyé sans action de l'utilisateur.

## 2. Installation et prérequis

La solution se nomme `KsgaEmailTemplate` (version 1.0.0.0, éditeur KSGA Consulting). Elle est téléchargeable sur la page de la solution en version **gérée**. La version **non gérée** est disponible dans le dossier `download/` du dépôt GitHub.

1. Dans Power Apps, ouvrir Solutions, puis Importer une solution, et choisir le fichier. En ligne de commande : `pac solution import --path KsgaEmailTemplate.zip --publish-changes`.
2. Renseigner, si l'assistant les propose, les variables d'environnement (voir 12). Les valeurs par défaut conviennent pour un premier essai.
3. Terminer l'import, puis **recharger l'application** (Ctrl+F5). Après un import, l'application peut afficher l'ancien formulaire une ou deux ouvertures, le temps que le cache de métadonnées se renouvelle.

**Contenu de la solution**

| Composant | Rôle |
| --- | --- |
| Table `ksga_emailtemplate` | Les templates |
| Table `ksga_emailtemplateparameter` | Les paramètres d'un template |
| Application Éditeur KSGA | Deux entrées de menu : Email templates et Settings |
| Ressources web | L'éditeur et le sélecteur (une seule application Angular), les scripts du formulaire et du bouton, la page de retour d'authentification Microsoft, les icônes |
| 5 variables d'environnement | `ksga_Delivery`, `ksga_GraphSignIn`, `ksga_GraphClientId`, `ksga_GraphTenantId`, `ksga_AllowSend` |

**Rôles de sécurité.** La solution ne livre pas de rôle : les deux tables sont à propriétaire utilisateur, leurs droits se donnent comme pour toute table.

| Qui | Droit nécessaire |
| --- | --- |
| Utilisateur qui crée des e-mails depuis le sélecteur | Lecture des tables `ksga_emailtemplate` et `ksga_emailtemplateparameter`, et création d'activités e-mail |
| Auteur de templates | Création, écriture et suppression sur les deux tables, et accès à l'application Éditeur KSGA |
| Créateur de boutons | Le droit de personnaliser : un bouton est une action d'application (voir 11) |

Les templates d'exemple ne font pas partie de la solution, car ce sont des données. Le dépôt GitHub contient le générateur `seed/build-templates.mjs`, qui produit 26 templates (8 pour les contacts, 8 pour les comptes, 10 pour les opportunités, dont 4 avec paramètres) : le JSON de chacun se colle dans l'onglet Document d'un nouveau template (voir 5.9). La démo du site montre ces templates.

## 3. Les tables

### 3.1 ksga_emailtemplate

| Colonne | Rôle |
| --- | --- |
| Nom (`ksga_name`) | Nom du template, affiché sur la carte du sélecteur |
| Table (`ksga_entityname`) | Table cible, par exemple `contact`. Elle se choisit **à la création** et ne se modifie plus |
| Catégories (`ksga_categories`) | Étiquettes séparées par `\|`, par exemple `Client\|Suivi`. Le sélecteur filtre dessus |
| Description (`ksga_description`) | 300 caractères au plus, affichés sur la carte |
| Mode (`ksga_mode`) | Create, Check and create (défaut) ou Check, create and send (voir 7) |
| Document (`ksga_jsontemplate`) | Le JSON du template, écrit par l'éditeur |

### 3.2 ksga_emailtemplateparameter

Un enregistrement par paramètre, lié à son template (suppression en cascade). Ses colonnes sont détaillées dans la partie 6. Le formulaire du template les liste dans l'onglet Parameters.

## 4. Créer un template

1. Ouvrir l'application Éditeur KSGA, table Email templates, puis Nouveau.
2. Saisir le **nom**, puis choisir la **table** : une aide au choix propose la recherche par nom affiché ou nom logique, des raccourcis (contact, compte, opportunité…) et signale les tables personnalisées. La table ne se change plus après l'enregistrement.
3. Renseigner les catégories (saisie en étiquettes), la description et le mode.
4. Enregistrer, puis cliquer sur **Éditer** dans la barre de commandes : l'éditeur s'ouvre en pleine page. Le bouton enregistre d'abord le formulaire s'il est modifié.

Dans cet ordre : le nom, la description, le mode, la **table** (obligatoire, verrouillée après l'enregistrement), les **catégories** (saisir, puis Ajouter), puis Enregistrer. Le bouton **Éditer** de la barre de commandes ouvre alors l'éditeur dans une fenêtre.

![Le formulaire du template : table et catégories choisies, template enregistré](docs/img/et-build-form.fr.png)

Sur le formulaire, tout est en lecture seule sauf le nom, les catégories, la description et le mode ; un aperçu du template s'affiche sous les champs. Les paramètres se gèrent dans l'onglet Parameters (voir 6).

### 4.1 Un template de A à Z

Le parcours A de la démo déroule cet exemple (une offre sur une opportunité) ; chaque étape correspond à un geste de l'éditeur.

1. **Champs et relation.** Dans l'arbre Données, **+ Champs** ouvre la liste des champs de la table (filtre, un clic sur une ligne l'ajoute) ; **+ Relation** donne accès aux champs d'une fiche liée, ici le contact. Un clic sur **+** à droite d'un champ l'insère à l'endroit du curseur : dans À, dans l'objet ou dans le corps. Le texte se tape directement dans le message.

![Ajout des champs de l'opportunité](docs/img/et-build-fields.fr.png)

2. **Condition.** Le bouton Condition ouvre « Afficher si toutes (ou au moins une) des règles sont vraies » : un champ, un opérateur, une valeur. Les textes Alors et Sinon se tapent ensuite dans le bloc.

![La condition sur la probabilité](docs/img/et-build-condition.fr.png)

3. **Tableau dynamique.** Le bouton Tableau demande la source (une relation 1-N), puis les colonnes, les lignes (filtre, tri), le regroupement et les totaux, et le style.

![Le message construit : destinataire, objet, deux paragraphes, condition et tableau](docs/img/et-build-table.fr.png)

4. **Résultat.** L'onglet Test calcule le message avec les données d'une fiche. Avec la première opportunité (probabilité 70), la condition affiche le texte Alors :

![Résultat avec la première opportunité](docs/img/et-build-result.fr.png)

Avec la seconde (probabilité 30), c'est le texte Sinon, et le tableau montre ses propres lignes et son propre total :

![Résultat avec la seconde opportunité](docs/img/et-build-result2.fr.png)

## 5. L'éditeur

L'éditeur a trois onglets : Éditeur, Document et Test. Le document JSON est la source de vérité : les clés inconnues sont conservées, et un aller-retour sans modification ne change rien. La pastille **Problèmes**, en haut, liste ce qui ne va pas : structure invalide, donnée inconnue, condition ou tableau introuvable.

### 5.1 Destinataires, objet et corps

L'en-tête contient les destinataires **À**, **Cc** et **Cci** (Cci apparaît quand il est rempli), l'**objet** et le corps. Chaque destinataire est une adresse saisie librement ou une donnée de l'arbre (par exemple l'e-mail du contact). L'objet accepte du texte et des données. Si aucun destinataire « À » n'est trouvé pour une fiche, le brouillon est créé quand même et l'aperçu le signale.

### 5.2 L'arbre Données

À gauche, l'arbre Données propose ce que le message peut utiliser :

| Groupe | Contenu |
| --- | --- |
| La fiche | Ses champs (+ Champs) et ses relations N-1 (+ Relation), à plusieurs niveaux |
| Utilisateur connecté | Ses champs et ses relations, par exemple pour la signature |
| Contexte | Le lien vers l'enregistrement, l'adresse de l'organisation, la date du jour |
| Variables d'environnement | Celles de l'organisation (hors secrets), ajoutées par + Variables |
| Paramètres | Ceux de la table `ksga_emailtemplateparameter` du template (voir 6) |
| Tableaux | Les tableaux 1-N du template (voir 5.6) |

Un clic insère la donnée à l'endroit du curseur. Pour une variable d'environnement, la balise est **dynamique** (valeur lue à l'envoi) ; le bouton « T » copie la valeur actuelle en **texte fixe**.

### 5.3 Insérer une donnée et ses options

Une donnée insérée est une balise bleue dans le corps. Un double-clic ouvre ses options :

- **Affichage** : la valeur, ou le libellé du champ.
- **Format** : nombre (décimales), montant (devise, décimales), date, date et heure (modèle libre, par exemple `dd/MM/yyyy`), oui / non (libellés choisis).
- **Valeur si vide** : un texte de remplacement. Le réglage général `onEmpty` du document s'applique ensuite.

### 5.4 Mise en forme

Le panneau de mise en forme se replie en rail : un seul panneau latéral est ouvert à la fois.

- **Texte** : gras, italique, souligné, barré, couleurs du texte et du fond (palette du modèle), police, taille libre en px, exposant, indice, espacement des lettres, casse. La mise en forme d'une balise s'applique à toute sa valeur.
- **Styles** : 7 styles prêts (titre, sous-titre, accroche, texte, étiquette, note, mention légale) et des styles du modèle créés à partir d'un paragraphe.
- **Paragraphes et listes** : interligne, espaces avant et après, retraits, listes à puces (disque, cercle, carré) ou numérotées (1. a. A. i. I.), sous-listes à n'importe quel niveau (Tab et Maj+Tab), motifs (barre, info, succès, attention, erreur, citation) et séparateurs (fine, épaisse, pointillée, tirets, double).
- **Tableaux de mise en page** : insertion (lignes × colonnes), lignes et colonnes, fusion et scission de cellules, alignement de la cellule, fond, bordures propres à chaque tableau (aucune, toutes, contour, entre les cellules, lignes horizontales ou verticales ; trait continu, tirets, pointillés, double ; couleur et épaisseur), styles de tableau (en-tête, lignes alternées, espacement, pleine largeur), tableaux imbriqués.
- **Images** : collées (Ctrl+V), déposées ou choisies. Elles sont **incorporées en base64**, réduites à 800 px de large (les GIF sont conservés) ; formats PNG, JPEG, GIF et WebP. Un clic sur l'image règle largeur, hauteur (proportions verrouillables) et habillage du texte.
- **Bannière** : une image de 600 px ajoutée à la fin du message, avec position et lien facultatif.
- **Arrière-plan** : une couleur et / ou une image derrière tout le message, avec largeur (pleine ou 480 à 800 px), hauteur minimale, taille, position et répétition de l'image, marge intérieure et visibilité de 10 à 100 %.
- **Blocs prêts** : deux colonnes, trois colonnes, encadré promotion, pied de page avec mentions légales.

### 5.5 Conditions Si / Sinon si / Sinon

Le bouton Condition ouvre une fenêtre « Afficher si toutes (ou au moins une) des règles sont vraies » ; elle insère un bloc avec une partie **Alors**, des parties **Sinon si** (bouton « + Sinon si ») et une partie **Sinon**. Chaque partie est un texte éditable. L'aperçu évalue Alors, puis chaque Sinon si dans l'ordre, puis Sinon.

Une règle compare une donnée à une valeur : `est égal à`, `est différent de`, `est supérieur (ou égal) à`, `est inférieur (ou égal) à`, `contient`, `ne contient pas`, `commence par`, `est dans la liste`, `n'est pas dans la liste`, `est vide`, `n'est pas vide`. Pour un tableau : `a au moins une ligne`, `n'a aucune ligne`. Les opérateurs proposés dépendent du type du champ (texte, nombre, montant, date, choix, oui / non). Plusieurs règles se combinent en **ET** ou en **OU**.

Une comparaison avec une donnée vide est fausse, sauf `est vide`, `est différent de`, `n'est pas dans la liste` et `ne contient pas`. Les conditions avancées (groupes imbriqués) s'affichent mais ne se modifient que dans l'onglet Document.

### 5.6 Tableaux dynamiques

Un tableau dynamique affiche les lignes d'une relation 1-N de la fiche (les opportunités d'un compte, les tâches d'un contact, les produits d'une opportunité…).

| Onglet | Réglages |
| --- | --- |
| Source | La relation 1-N de la table, cherchée dans une liste (`entité · colonne de liaison`), et le nom du tableau |
| Colonnes | Champs, titre, alignement, format et ordre ; champs d'une relation, sur **2 niveaux** au plus |
| Lignes | **Filtre** (mêmes règles que les conditions), **tri** sur 3 critères au plus, limite de lignes, texte ou rien si le tableau est vide |
| Groupe | **Regroupement** par un champ, avec sous-totaux, et **total général** |
| Style | 8 styles prêts (grilles bleue, verte, orange, violette, grise, liste claire, simple, bandes par groupe), couleur d'accent, en-tête coloré, bordures, première colonne en gras, lignes alternées |

Les règles de couleur de ligne (`rowRules`) ne se modifient que dans l'onglet Document et ne s'appliquent pas à l'aperçu.

### 5.7 Liens dynamiques et boutons d'action

Un lien a un texte et une adresse composés d'une suite de morceaux, **texte fixe** ou **donnée**, dans l'ordre voulu. Les adresses acceptent seulement `https`, `http`, `mailto` et `tel`. Les données placées après du texte dans l'adresse sont encodées. Un lien peut s'ouvrir dans un nouvel onglet ou s'afficher comme **bouton** : fond, couleur, rayon, taille (petit, moyen, grand) et pleine largeur. Un bouton est écrit comme un tableau d'une cellule, ce qui le rend compatible avec Outlook.

### 5.8 L'onglet Test

L'onglet Test calcule le message sans rien envoyer ni enregistrer. On choisit un enregistrement avec « Choisir dans une vue… » ou par GUID, on renseigne les paramètres du template (tous, utilisés ou non), puis l'aperçu affiche destinataires, objet et corps. Le bouton **Tester** n'apparaît que lorsque l'enregistrement est choisi et que les paramètres obligatoires sont remplis, sans valeur hors règles.

Limites de l'aperçu : les appels API (`model.apis`) ne sont pas exécutés (valeur vide, signalée) ; un champ du template absent de la table est ignoré et signalé. L'aperçu s'affiche dans une zone isolée, sans script.

### 5.9 L'onglet Document

L'onglet Document montre le JSON `ksga_jsontemplate`, avec un bouton Formater. C'est aussi là que se collent les templates d'exemple. Structure minimale d'un document vide :

```json
{
  "schemaVersion": 1,
  "language": 1036,
  "status": "draft",
  "model": { "root": { "fields": [] } },
  "subject": [],
  "body": ""
}
```

`subject` est un tableau, `body` une chaîne HTML. La colonne accepte 1 048 576 caractères : l'éditeur avertit à 85 % et refuse d'enregistrer au-delà. Les images en base64 en sont la première cause.

### 5.10 Compatibilité Outlook

Les messageries ne respectent qu'une partie du HTML. L'éditeur n'écrit que ce qu'elles acceptent : tableaux de mise en page (`role="presentation"`, `cellpadding`, `cellspacing`, `border="0"`), styles **en ligne**, couleurs de fond à la fois en style et en attribut `bgcolor`, largeurs en attributs ou en pixels, aucune position absolue, aucun formulaire, aucun script.

Ce qui se dégrade proprement : les coins arrondis (carrés dans Outlook pour Windows), `text-transform` et `letter-spacing` selon la version. Les images en base64 ne s'affichent pas dans Outlook pour Windows : utiliser une adresse https pour lui.

### 5.11 Langue de l'interface

L'interface de l'éditeur, du sélecteur et des Settings existe en **anglais, français, espagnol, portugais et italien**. Par défaut, elle suit la langue de l'utilisateur dans Dynamics (toute autre langue donne l'anglais). Le sélecteur de langue de la barre du haut mémorise le choix. Le contenu des e-mails n'est jamais traduit.

## 6. Les paramètres

Un paramètre est une valeur que l'utilisateur renseigne au moment de choisir le template : une remise, une date de rendez-vous, un contact invité. Il se déclare dans l'onglet Parameters du template, une ligne par paramètre, puis s'insère dans le message depuis l'arbre Données.

### 6.1 Les colonnes d'un paramètre

| Colonne | Rôle |
| --- | --- |
| Nom (`ksga_name`) | Libellé affiché à l'utilisateur |
| Clé (`ksga_key`) | Clé technique : minuscules, chiffres et `_` |
| Type (`ksga_type`) | Voir 6.2 |
| Obligatoire (`ksga_required`) | Le message ne s'affiche pas tant qu'il est vide |
| Lignes (`ksga_lines`) | Texte : au-delà de 1, le champ est multiligne |
| Min et Max (`ksga_min`, `ksga_max`) | Bornes des nombres et des montants |
| Avec heure (`ksga_withtime`) | Date : ajoute l'heure |
| Dates autorisées (`ksga_datepolicy`) | Voir 6.3 |
| Options (`ksga_choices`) | Choix : une option par ligne, `libellé` ou `valeur\|libellé` |
| Table, vue, maximum | Recherche : voir 6.4 |
| Aide (`ksga_hint`) | Texte affiché sous le champ |

Il n'y a pas de valeur par défaut : le champ part vide, sauf si le bouton fournit une valeur (voir 11).

### 6.2 Les 12 types

| Type | Saisie | Remarques |
| --- | --- | --- |
| Texte | Une ligne ou une zone | Nombre de lignes réglable |
| E-mail | Adresse e-mail | |
| Adresse web | URL | |
| Téléphone | Numéro | |
| Nombre entier | Entier | Bornes min et max |
| Nombre décimal | Décimal | Bornes min et max |
| Nombre flottant | Flottant | Bornes min et max |
| Montant | Montant | Bornes min et max |
| Date | Date, avec ou sans heure | Dates autorisées |
| Choix | Une option | Libellé affiché, valeur stockée |
| Choix multiples | Plusieurs options | Cases à cocher |
| Recherche | Un enregistrement d'une table | Voir 6.4 |

### 6.3 Les dates autorisées

| Valeur | La date doit être |
| --- | --- |
| Toutes | Quelconque |
| Aujourd'hui ou après | Aujourd'hui ou plus tard |
| Après aujourd'hui | Strictement après aujourd'hui |
| Aujourd'hui ou avant | Aujourd'hui ou plus tôt |
| Avant aujourd'hui | Strictement avant aujourd'hui |

### 6.4 Le paramètre de type Recherche

Un paramètre de recherche choisit un enregistrement : sa **table**, une **vue** qui filtre les enregistrements proposés (vide : tous) et le **nombre maximal** proposé (50 par défaut). Il se comporte comme la fiche : dans l'arbre Données, il a ses propres champs et relations. Les balises sont `param.<clé>` (le nom de l'enregistrement choisi) et `param.<clé>.<champ>` (un de ses champs).

### 6.5 Dans le message

- Insérer `param.<clé>` comme une donnée : elle peut avoir un format et une valeur si vide.
- Tester un paramètre dans une condition : tous les types, y compris `est vide` et `n'est pas vide` pour un paramètre non rempli.
- L'utilisateur voit d'avance les **règles** sous chaque champ (« La valeur doit être comprise entre 0 et 30 », « La date doit être après aujourd'hui »), puis les erreurs de saisie.

### 6.6 Les quatre templates à paramètres livrés

| Template | Paramètres |
| --- | --- |
| Opportunité – Proposition personnalisée | Formule (choix, obligatoire), remise en % (décimal de 0 à 30), valable jusqu'au (date après aujourd'hui, obligatoire), message personnel (texte de 4 lignes) |
| Contact – Invitation à un événement | Nom de l'événement (texte), date et heure (à partir d'aujourd'hui), lieu (choix), nombre de places (entier de 1 à 10), collègue invité (recherche contact avec fonction et e-mail) |
| Compte – Compte rendu de réunion | Date de la réunion (jusqu'à aujourd'hui), résumé (texte de 6 lignes), budget évoqué (montant de 0 à 1 000 000), contact sponsor (recherche contact), prochaine étape (texte) |
| Opportunité – Relance personnalisée | Ton du message (cordial ou ferme), réponse souhaitée avant le (date après aujourd'hui), téléphone de rappel, lien vers la proposition (adresse web) |

## 7. Le mode d'un template

Le mode, réglé sur le template, décide de ce que fait le clic dans le sélecteur.

| Mode | Ce que voit l'utilisateur |
| --- | --- |
| **Create** | Un clic sur la carte crée le brouillon et l'ouvre tout de suite. S'il y a des paramètres à saisir, l'étape Vérifier s'affiche d'abord |
| **Check and create** (défaut) | L'étape Vérifier : paramètres, aperçu et destinataires. Le bouton Créer l'e-mail crée puis ouvre le brouillon |
| **Check, create and send** | Même étape Vérifier, puis deux boutons : Créer le brouillon seulement et Créer et envoyer. L'envoi demande une confirmation : « Envoyer maintenant à n destinataire(s) » et **Oui, envoyer** |

Pour le mode d'envoi :

- si l'envoi n'est pas autorisé dans Settings (voir 9), seul le brouillon est créé et le sélecteur l'indique ;
- sans destinataire, l'envoi est impossible ;
- si l'envoi échoue, le brouillon reste créé et le message d'erreur s'affiche ;
- à la fin, l'écran Terminé annonce « E-mail envoyé » ou « Brouillon créé » avec Ouvrir l'e-mail et Fermer.

## 8. Le sélecteur

Le sélecteur s'ouvre depuis le bouton Email template de la barre de commandes. Il reçoit la table et la fiche affichée ; rien n'est écrit en dur pour une table.

1. **Choisir** : une grille de cartes (nom, description, catégories, badge de mode) pour les templates actifs de la table, avec recherche sur le nom et la description, et filtre par catégories. Si le bouton impose des catégories, elles s'affichent en haut et seuls les templates qui en portent une sont proposés. S'il n'en reste qu'un, il est présélectionné, mais rien n'est créé avant un clic.
2. **Vérifier** : le template et ses paramètres à gauche, l'aperçu à droite avec À, Cc, Cci et Objet. L'aperçu se recalcule à chaque saisie. La barre du bas dit ce qui va se passer.
3. **Terminé** : le résultat et l'ouverture de l'e-mail.

![Le sélecteur sur une opportunité : les templates de la table](docs/img/et-selector.fr.png)

Un template avec paramètres s'ouvre sur l'étape Vérifier, où les règles s'affichent sous chaque champ :

![Étape Vérifier d'un template à paramètres, avec l'aperçu du message](docs/img/et-check.fr.png)

**Ce qui est créé.** Selon Settings (voir 9) : une activité e-mail Dynamics en **brouillon**, liée à la fiche (champ « Concerne »), avec l'utilisateur comme expéditeur et les destinataires résolus ; ou un **brouillon Outlook**. Le brouillon Dynamics s'ouvre et le sélecteur se ferme.

![Le brouillon créé dans Dynamics](docs/img/et-draft.fr.png)

## 9. Settings

L'entrée Settings de l'application Éditeur KSGA est l'unique emplacement de réglage. Les valeurs sont des variables d'environnement Dataverse (voir 12).

![L'écran Settings](docs/img/et-settings.fr.png)

| Réglage | Effet |
| --- | --- |
| **Où créer l'e-mail** | E-mail du CRM (activité e-mail en brouillon, par défaut), Brouillon Outlook, ou Les deux au choix de l'utilisateur. Avec « Les deux », la création directe d'un template en mode Create est désactivée |
| **Connexion Microsoft** | Authentification unique (par défaut) ou fenêtre de connexion. Ce choix concerne la connexion à Microsoft Graph, pas la destination |
| **Identifiant de l'application et tenant** | L'application Microsoft Entra utilisée pour les brouillons Outlook (voir 10) |
| **Autoriser l'envoi** | Interrupteur général, **désactivé par défaut**. Désactivé, les templates en mode envoi ne créent que le brouillon |
| **Tester la connexion** | Trois contrôles : application renseignée, connexion Microsoft, boîte Outlook accessible (droit d'écrire des brouillons) |

Laisser l'envoi désactivé dans les environnements de développement et de test.

## 10. Brouillon Outlook (Microsoft Graph)

Le brouillon Outlook se crée directement dans la boîte de l'utilisateur, par Microsoft Graph. Il demande une inscription d'application dans Microsoft Entra, à faire une seule fois :

1. Dans le portail Microsoft Entra, Inscriptions d'applications, Nouvelle inscription, comptes de cet annuaire, plateforme **Application monopage (SPA)**.
2. Ajouter comme URI de redirection l'adresse affichée dans Settings : `<organisation>/WebResources/ksga_EmailTemplateAuth.html`.
3. Autorisations d'API, Microsoft Graph, **déléguées** : `Mail.ReadWrite` et `User.Read`. Accorder le consentement pour l'organisation.
4. Copier l'**identifiant d'application (client)** dans Settings, avec le tenant (`organizations` par défaut pour tout compte professionnel), enregistrer, puis tester la connexion.

Le brouillon s'ouvre dans Outlook sur le web. Les images en base64 y deviennent des pièces jointes en ligne. Ce brouillon est dans la boîte Outlook : il n'est pas une activité e-mail de Dynamics et n'a pas de « Concerne ».

**Connexion.** En authentification unique, l'éditeur utilise le jeton en cache, puis une connexion silencieuse avec la session Microsoft de Dynamics, et n'ouvre une fenêtre que si Microsoft l'exige. Si le consentement des utilisateurs est interdit dans le tenant, un administrateur doit l'accorder une fois. Si les cookies tiers sont bloqués, la connexion passe par la fenêtre.

## 11. Les boutons « Email template »

Un bouton est une **action de barre de commandes** d'une table, pour une application. Il ouvre le sélecteur sur la fiche affichée. Seules les tables qui ont des templates sont proposées. Les boutons se gèrent depuis Settings, dernière section : liste (icône, table, application, catégories, règle), Modifier, Retirer et Ajouter un bouton.

![Le bouton dans la barre de commandes d'une opportunité](docs/img/et-bar.fr.png)

### 11.1 Créer un bouton

La fenêtre d'ajout suit quatre étapes :

1. **Table et application** : les tables qui ont des templates, avec leur nombre ; l'application modèle dont la barre est concernée.
2. **Aspect** : libellé, **titre et sous-titre de l'infobulle** (affichés au survol ; titre vide : le libellé), catégories (saisie libre ou puces tirées des templates de la table, vides : toutes), **icône**.
3. **Position** : la barre de commandes réelle du formulaire s'affiche. On **fait glisser le bouton orange** à l'endroit voulu, ou on utilise les flèches. Un numéro d'ordre est calculé ; si aucun entier ne sépare les voisins, la suite contiguë des boutons Email template est renumérotée (jamais les commandes de Dynamics).
4. **Règle d'accès** (facultatif) : voir 11.3.

![La fenêtre d'ajout d'un bouton, avec la barre de commandes réelle](docs/img/et-dialog.fr.png)

**Icônes.** Trois possibilités : la galerie de 22 icônes de la solution, une **ressource web image** (SVG ou PNG) de l'organisation, ou l'**import d'un fichier SVG** (200 Ko au plus, sans `<script>`, `<foreignObject>`, `<iframe>`, `javascript:` ni attribut `on…=`), enregistré comme ressource web de la solution par défaut.

### 11.2 Modifier et retirer

**Modifier** rouvre la fenêtre : table et application sont fixes ; libellé, infobulle, catégories, icône, position et règle changent. Le template imposé et les paramètres fournis par le bouton sont conservés. **Retirer** supprime le bouton.

### 11.3 La règle d'accès

Un bouton moderne ne peut pas être masqué ou grisé par une règle JavaScript. La règle est donc évaluée **au clic** : le bouton reste visible.

1. Écrire une fonction dans une ressource web JavaScript, avec le contexte du formulaire en argument.
2. La choisir dans la fenêtre (ressource web, puis nom complet de la fonction).
3. La fonction renvoie `true` (le sélecteur s'ouvre), `false` (message « non disponible ») ou un texte (affiché à l'utilisateur).

Modèle de fonction proposé par la fenêtre :

```javascript
var Rules = Rules || {};

Rules.canOpen = function (formContext) {
    var status = formContext.getAttribute("statecode");

    if (status && status.getValue() !== 0) {
        return "L'enregistrement est inactif.";
    }

    return true;
};
```

### 11.4 Publication et rechargement

Chaque création, modification ou retrait est **publié** : comptez **1 à 2 minutes**, pendant lesquelles les boutons n'apparaissent pas. Il faut ensuite **recharger l'application** par Ctrl+F5 : les navigateurs et le cache de l'application gardent l'ancienne barre.

### 11.5 Appeler le sélecteur autrement

La ressource web `ksga_EmailTemplateSelector.js` expose deux points d'entrée, utiles pour un bouton du ruban classique ou une page personnalisée :

| Fonction | Usage |
| --- | --- |
| `Ksga.EmailTemplate.Selector.open({ entity, id, categories, templateId, params })` | Depuis n'importe quel contexte |
| `Ksga.EmailTemplate.Selector.openFromForm(PrimaryControl, categories, templateId, paramsJson, ruleWebResource, ruleFunction)` | Fonction d'un bouton de formulaire |

`categories` est une liste séparée par `\|`, `templateId` impose un template (la liste est sautée) et `paramsJson` est un objet JSON de valeurs de paramètres préremplies ; une valeur `@colonne` est lue sur le formulaire, par exemple `{"partner":"@parentaccountid","discount":"10"}`.

## 12. Variables d'environnement

Les cinq réglages sont des variables d'environnement : ils suivent la solution, se règlent à l'import et se changent dans Settings.

| Variable | Rôle | Valeurs | Par défaut |
| --- | --- | --- | --- |
| `ksga_Delivery` | Où créer l'e-mail | `crm`, `graph`, `both` | `crm` |
| `ksga_GraphSignIn` | Connexion à Microsoft Graph | `sso`, `popup` | `sso` |
| `ksga_GraphClientId` | Identifiant de l'application Microsoft Entra | Un GUID | Vide |
| `ksga_GraphTenantId` | Tenant Microsoft Entra | Un identifiant de tenant ou `organizations` | `organizations` |
| `ksga_AllowSend` | Autoriser l'envoi | Oui / non | Non |

Elles se règlent dans l'écran Settings, ou dans Power Apps, Solutions, Variables d'environnement. Les variables d'environnement utilisées dans un **message** sont une autre chose : elles se choisissent dans l'arbre Données (voir 5.2).

## 13. Limites et dépannage

| Constat | Explication et remède |
| --- | --- |
| Le bouton n'apparaît pas | La publication prend 1 à 2 minutes, puis il faut recharger par Ctrl+F5. Après une modification, les caches du navigateur peuvent retarder le changement |
| Le bouton ne se masque pas ni ne se grise | Un bouton moderne ne le permet pas avec une règle JavaScript : la règle est évaluée au clic |
| Les images n'apparaissent pas dans Outlook pour Windows | Les images en base64 ne s'y affichent pas : utiliser une adresse https |
| Aucun e-mail n'est envoyé | L'envoi est désactivé par défaut (voir 9), et le mode du template doit être Check, create and send |
| « Aucun destinataire » | La donnée d'adresse est vide pour cette fiche : renseigner la fiche, ou ajouter un destinataire fixe |
| Le brouillon refuse un destinataire | L'organisation peut refuser l'envoi à un destinataire non résolu : l'adresse est rattachée à un contact, un utilisateur, un prospect ou un compte quand c'est possible |
| Impossible d'ajouter un bouton | Créer un bouton demande le droit de personnaliser, et la table doit avoir au moins un template |
| Le sélecteur ne liste rien | Aucun template actif sur cette table, ou aucun ne porte la catégorie du bouton |
| Le template est refusé à l'enregistrement | Le JSON dépasse 1 048 576 caractères : réduire ou remplacer les images en base64 |
| Une valeur manque dans l'aperçu | Un champ du template absent de la table est ignoré et signalé dans les remarques |
| La connexion Outlook échoue | Vérifier l'application Entra (type SPA, URI de redirection, autorisations déléguées) et le consentement ; en cas de cookies tiers bloqués, utiliser la fenêtre de connexion |

## 14. Exemples guidés

Les trois exemples reprennent la démo : un template livré, une fiche fictive et le message calculé par le moteur de l'éditeur. Les adresses sont fictives.

### 14.1 Contact : suite à un échange téléphonique

**Template.** Contact – Suite à notre échange téléphonique (catégories Client et Suivi, mode Check and create) : un compte rendu d'appel avec un tableau d'actions fixes, un **tableau dynamique** des tâches ouvertes du contact (filtre sur l'état ouvert, tri par échéance) et des conditions Si / Sinon si / Sinon qui choisissent le moyen de rappel selon les coordonnées connues (mobile, téléphone fixe ou aucun).

**Données.** Contact Heriberto Nathan, directeur commercial chez Fabrikam, Inc., avec un téléphone fixe et un mobile ; deux tâches ouvertes et une tâche terminée. L'utilisateur connecté est Camille Durand.

**Résultat.**

- À : `heriberto.nathan@fabrikam.example` ; Cc : le propriétaire ; objet : « Suite à notre échange – Heriberto Nathan ».
- Le tableau des tâches ne montre que les deux tâches ouvertes, triées par échéance, avec date, priorité et statut formatés.
- Comme le contact a un mobile, la condition écrit « Je vous rappelle sur votre mobile (+33 6 11 22 33 44) » ; pour un contact sans mobile ni téléphone, la branche Sinon demande de communiquer un numéro en répondant au message.

![Le sélecteur sur un contact : aperçu du message calculé](docs/img/et-ex1.fr.png)

### 14.2 Compte : revue trimestrielle

**Template.** Compte – Revue trimestrielle des opportunités (Client et Suivi) : chiffres clés, opportunités **regroupées par statut** avec sous-totaux et total général, demandes de support ouvertes regroupées par priorité, et un paragraphe qui dépend du chiffre d'affaires.

**Données.** Compte Fabrikam, Inc. : 6 200 000 € de chiffre d'affaires, 320 salariés, à Lyon ; trois opportunités (une gagnée, deux en cours) et trois demandes de support (deux ouvertes).

**Résultat.**

- Objet : « Revue trimestrielle – Fabrikam, Inc. » ; destinataire : le contact principal.
- Le tableau des projets montre le groupe « Gagnée » (9 000 €), le groupe « En cours » (sous-total 50 500 €) et le **total général de 59 500 €**, montants et dates dans les formats du template.
- Les demandes ouvertes sont groupées par priorité (Haute, puis Normale) ; la demande résolue est filtrée.
- À partir de 1 000 000 € de chiffre d'affaires, la condition ajoute un comité de pilotage semestriel (Trey Research, avec 2 400 000 €, le reçoit aussi) ; en dessous, ce paragraphe disparaît.

![Le sélecteur sur un compte : opportunités regroupées et total général](docs/img/et-ex2.fr.png)

### 14.3 Opportunité : proposition personnalisée (paramètres)

**Template.** Opportunité – Proposition personnalisée (Client et Offre) : quatre paramètres demandés à l'utilisateur, utilisés dans le texte et dans des conditions sur la formule choisie.

**Données et valeurs.** Opportunité « 10 Airpot XL Coffee Makers for Alpine Ski House » (54 000 €, clôture le 29/01/2027). L'utilisateur choisit la formule **Pro**, une remise de **10** (entre 0 et 30), une validité au 31/12/2026 (après aujourd'hui) et un message personnel.

**Résultat.**

- Objet : « Votre proposition Pro – 10 Airpot XL Coffee Makers for Alpine Ski House » ; À : le contact de l'opportunité.
- Le message personnel apparaît sous la formule seulement s'il est rempli (`param.message` non vide).
- Le bloc « Remise accordée : 10,0 % » n'apparaît que si une remise est saisie ; la description de la formule vient d'une condition sur `param.offer`.
- Un bouton de lien dynamique « Valider la proposition » ferme le message.

![Le sélecteur sur une opportunité : paramètres préremplis et aperçu](docs/img/et-ex3.fr.png)

### 14.4 Contact : invitation à un webinaire

**Template.** Contact – Invitation à notre prochain webinaire (Client et Marketing) : un arrière-plan de message, une bannière, des cartes de chiffres (date, heure, durée), un programme en quatre étapes, un bouton d'inscription et une mention légale ; une condition adapte une phrase à la fonction du contact.

**Résultat pour Heriberto Nathan** (directeur commercial) : objet « Heriberto, vous êtes invité(e) à notre webinaire », et la phrase « Pour vous, commercial(e) : une session dédiée aux relances et au suivi du pipeline ». Un contact à une autre fonction reçoit une autre phrase.

![Invitation à un webinaire : bannière, cartes et programme](docs/img/et-res1.fr.png)

### 14.5 Compte : renouvellement de contrat

**Template.** Compte – Renouvellement de contrat (Client et Relance) : un bandeau, un **comparatif fixe en trois options** dont chaque ligne porte un bouton d'action, et un tableau dynamique des projets en cours, présent seulement si le compte en a (condition « a au moins une ligne »).

**Résultat pour Fabrikam, Inc.** : trois options avec leurs boutons, puis les deux projets en cours (32 000 € et 18 500 €) et le total général de 50 500 €.

![Renouvellement : trois options avec boutons et projets en cours](docs/img/et-res2.fr.png)

### 14.6 Opportunité : clôture d'une affaire perdue

**Template.** Opportunité – Clôture : affaire perdue (Client et Suivi) : un message courtois, un **sondage en un clic** (un bouton par raison) et un ton qui dépend de l'enjeu.

**Résultat pour « 10 Airpot XL Coffee Makers for Alpine Ski House »** : l'enjeu étant important, le message ajoute « votre retour nous serait particulièrement précieux », puis propose les quatre raisons (le prix, les délais, un autre fournisseur, le besoin a changé).

![Affaire perdue : sondage en un clic](docs/img/et-res3.fr.png)

Le bas de la page de démo présente le résultat de chacun des templates livrés, pour la fiche choisie.
