Ce guide explique comment fonctionne Email Templates, du premier template jusqu'à l'e-mail créé depuis une fiche. Pour une première prise en main, lisez les parties 1, 3, 5 et 8. Le reste se consulte selon le besoin. Les écrans Dynamics 365 sont ceux d'un environnement de développement, en anglais ; l'éditeur et le sélecteur s'affichent dans la langue de l'utilisateur (ici le français).

**Tester sans rien installer.** La [démo interactive](solutions/email-templates/demo) a quatre parcours, avec de vrais templates et des fiches fictives. A : un template se construit tout seul sous vos yeux et le résultat se calcule avec le vrai moteur. B : on choisit un template depuis une fiche (au choix avec le sélecteur avancé ou le sélecteur simple) et on crée le brouillon. C : on ajoute, modifie et retire le bouton. D : on exporte des templates vers un fichier et on les importe.

## 1. Comment ça marche

Email Templates permet d'écrire **une fois** un message type, puis de le créer **en un clic** depuis n'importe quelle fiche (un contact, un compte, une opportunité…). Le message se remplit tout seul avec les données de la fiche, change de texte selon des conditions, affiche des tableaux, et peut demander à l'utilisateur quelques informations avant d'être créé.

Trois personnes interviennent, chacune à son moment :

1. **L'auteur écrit un template** dans l'application « KSGA Email Templates » : le texte, les données de la fiche à insérer, les conditions, les tableaux, les valeurs à demander (les paramètres).
2. **L'administrateur pose un bouton « Email template »** dans la barre de commandes des fiches concernées, depuis l'écran Settings.
3. **L'utilisateur clique sur le bouton**, choisit un template, renseigne les paramètres s'il y en a, vérifie l'aperçu, puis crée le brouillon de l'e-mail. Un bouton peut aussi être réglé sur un template précis : le clic crée alors l'e-mail tout de suite, sans choisir.

Voici ce que voit l'utilisateur, sur une opportunité : le bouton dans la barre de commandes, puis la liste des templates proposés pour cette fiche.

![Les boutons Email template dans la barre de commandes d'une opportunité](docs/img/crm-bar.fr.png)

![Le sélecteur : les templates proposés pour l'opportunité affichée, groupés par catégorie](docs/img/et-selector.fr.png)

| Mot | Sens dans ce guide |
| --- | --- |
| Template | Un modèle de message : destinataires, objet et corps |
| Fiche | L'enregistrement affiché : un contact, un compte, une opportunité… |
| Paramètre | Une valeur que l'utilisateur renseigne au moment de choisir le template (une remise, une date…) |
| Catégorie | Le titre du groupe sous lequel un template apparaît dans le sélecteur (Premier contact, Suivi client…) |
| Tag | Un mot technique, jamais affiché, qui sert à choisir quels templates un bouton propose (Client, Relance…) |
| Mode | Ce qui se passe au clic sur un template : créer tout de suite, vérifier avant de créer, ou vérifier puis envoyer |
| Bouton | L'action de la barre de commandes qui ouvre le sélecteur sur la fiche affichée, ou qui crée l'e-mail d'un template précis |
| Sélecteur | L'écran où l'on choisit le template : avancé (liste groupée et aperçu) ou simple (petite fenêtre avec un menu) |
| Brouillon | L'e-mail créé, dans Dynamics ou dans Outlook : il n'est jamais envoyé sans action de l'utilisateur |

**Sécurité.** L'envoi est désactivé par défaut. Une fois autorisé, le sélecteur demande une confirmation avant d'envoyer, sauf pour un bouton réglé sur « Envoyer directement » (voir 7.2). Rien n'est envoyé sans un clic de l'utilisateur.

## 2. Installer la solution

La solution se nomme `KsgaEmailTemplate` (version 1.0.0.0, éditeur KSGA Consulting). Elle se télécharge sur la page de la solution, en version **gérée**.

1. Dans Power Apps, ouvrir Solutions, puis Importer une solution, et choisir le fichier.
2. Renseigner, si l'assistant les propose, les réglages de départ. Les valeurs par défaut conviennent pour un premier essai (voir 9).
3. Terminer l'import, puis **recharger l'application** (Ctrl+F5). Après un import, l'application peut afficher l'ancien formulaire une ou deux ouvertures, le temps que le cache se renouvelle.

L'import ajoute l'application **KSGA Email Templates**, avec deux entrées de menu : **Email templates** (la liste des templates) et **Settings** (les réglages et les boutons).

| Qui | Droit nécessaire |
| --- | --- |
| Utilisateur qui crée des e-mails depuis une fiche | Lire les templates et leurs paramètres, et créer des e-mails (activités) |
| Auteur de templates | Créer, modifier et supprimer des templates et des paramètres, et accéder à l'application KSGA Email Templates |
| Administrateur des boutons | Le droit de personnaliser : un bouton est une action d'application (voir 7) |

La solution ne livre pas de rôle de sécurité : ces droits se donnent comme pour n'importe quelle donnée Dynamics.

Les templates d'exemple de la démo ne sont pas inclus : chaque organisation écrit les siens.

## 3. Créer un template

### 3.1 Le formulaire

Dans l'application KSGA Email Templates, ouvrir **Email templates** : la liste montre tous les templates, ici ceux d'un environnement de test.

![La liste des templates](docs/img/crm-list.fr.png)

Cliquer sur **New** pour en créer un, ou ouvrir un template existant. Le formulaire demande, dans cet ordre :

1. Le **nom** : c'est le titre de la carte dans le sélecteur.
2. La **description** : 300 caractères au plus, affichés sous le nom dans le sélecteur.
3. Le **mode** : ce qui se passe quand l'utilisateur choisit le template (voir 6).
4. La **fiche concernée** (champ **Table**) : contact, compte, opportunité… C'est le type de fiche sur lequel le template sera proposé. Une aide propose la recherche par nom, des raccourcis pour les fiches courantes et signale les fiches personnalisées. Ce choix se fait **à la création** : une fois enregistré, il est verrouillé (le cadenas).
5. La **catégorie** (champ **Category**) : un texte libre, par exemple « Suivi client ». C'est le titre du groupe sous lequel le template apparaît dans le sélecteur. Les templates sans catégorie sont listés en premier, sans titre.
6. L'**ordre** (champ **Order**) : un nombre entier. Dans une catégorie, les templates s'affichent du plus petit au plus grand ; ceux sans ordre passent en dernier. On numérote de 10 en 10 pour pouvoir glisser un template entre deux autres.
7. Les **tags** : taper un mot puis cliquer sur **Add**. Un tag n'est jamais affiché à l'utilisateur : il sert aux boutons, qui peuvent ne proposer que les templates portant tel ou tel tag (Client, Offre, Relance…). Voir 7.

![Le formulaire d'un template : nom, description, mode, fiche concernée, catégorie, ordre et tags](docs/img/et-build-form.fr.png)

Enregistrer, puis cliquer sur **Edit** dans la barre de commandes : l'éditeur s'ouvre dans une fenêtre. Le bouton enregistre d'abord le formulaire s'il a été modifié.

Sous les champs, le formulaire affiche un **aperçu du template** : on y reconnaît les conditions (IF / THEN / ELSE) et les données insérées, par exemple un paramètre (voir 5).

![L'aperçu du template sous le formulaire](docs/img/crm-form-preview.fr.png)

Le propriétaire (Owner) est l'utilisateur à qui appartient le template. L'onglet **Parameters** liste les valeurs que le template demandera à l'utilisateur (voir 5).

### 3.2 Un template de A à Z

Le parcours A de la démo déroule cet exemple (une offre sur une opportunité) ; chaque étape correspond à un geste de l'éditeur.

1. **Choisir la fiche, la catégorie, l'ordre et les tags, puis enregistrer.**

![Le formulaire du template : fiche, catégorie, ordre et tags renseignés, template enregistré](docs/img/et-build-form.fr.png)

2. **Insérer des champs et une relation.** Dans l'arbre Données, **+ Champs** ouvre la liste des champs de la fiche (filtre, un clic sur une ligne l'ajoute) ; **+ Relation** donne accès aux champs d'une fiche liée, ici le contact. Un clic sur **+** à droite d'un champ l'insère à l'endroit du curseur : dans À, dans l'objet ou dans le corps. Le texte se tape directement dans le message.

![Ajout des champs de l'opportunité](docs/img/et-build-fields.fr.png)

3. **Ajouter une condition.** Le bouton Condition ouvre « Afficher si toutes (ou au moins une) des règles sont vraies » : un champ, un opérateur, une valeur. Les textes Alors et Sinon se tapent ensuite dans le bloc.

![La condition sur la probabilité](docs/img/et-build-condition.fr.png)

4. **Ajouter un tableau dynamique.** Le bouton Tableau demande la source (les fiches liées à afficher en lignes), puis les colonnes, les lignes (filtre, tri), le regroupement et les totaux, et le style.

![Le message construit : destinataire, objet, deux paragraphes, condition et tableau](docs/img/et-build-table.fr.png)

5. **Tester le résultat.** L'onglet Test calcule le message avec les données d'une fiche. Avec la première opportunité (probabilité 70), la condition affiche le texte Alors :

![Résultat avec la première opportunité](docs/img/et-build-result.fr.png)

Avec la seconde (probabilité 30), c'est le texte Sinon, et le tableau montre ses propres lignes et son propre total :

![Résultat avec la seconde opportunité](docs/img/et-build-result2.fr.png)

## 4. L'éditeur

L'éditeur s'ouvre en fenêtre depuis le bouton Edit. Il a trois onglets : **Éditeur** (on écrit), **Document** (le contenu du template en texte brut, pour un usage avancé) et **Test** (on voit le message calculé). L'en-tête rappelle le nom, la fiche concernée et les tags, avec la langue de l'interface et la pastille **Aucun problème** (ou la liste de ce qui ne va pas).

![L'éditeur : l'arbre des données à gauche, le message à droite](docs/img/crm-editor.fr.png)

### 4.1 Destinataires, objet et corps

L'en-tête contient les destinataires **À**, **Cc** et **Cci** (Cci apparaît quand il est rempli), l'**objet** et le corps. Chaque destinataire est une adresse saisie librement ou une donnée de l'arbre (par exemple l'e-mail du contact). L'objet accepte du texte et des données. Si aucun destinataire « À » n'est trouvé pour une fiche, le brouillon est créé quand même et l'aperçu le signale.

### 4.2 L'arbre Données

À gauche, l'arbre Données propose tout ce que le message peut utiliser :

| Groupe | Contenu |
| --- | --- |
| La fiche | Ses champs (+ Champs) et les champs des fiches liées (+ Relation), sur plusieurs niveaux : le contact d'une opportunité, son propriétaire, son compte… |
| Utilisateur connecté | Ses champs et ses relations, par exemple pour la signature |
| Contexte | Le lien vers la fiche, l'adresse de l'organisation, la date du jour |
| Paramètres | Les valeurs demandées à l'utilisateur par ce template (voir 5) |
| Variables d'environnement | Celles de l'organisation (hors secrets), ajoutées par + Variables |
| Tableaux | Les tableaux dynamiques du template (voir 4.6) |

Un clic sur **+** insère la donnée à l'endroit du curseur. Le mot **utilisé** s'affiche à côté des données déjà présentes dans le message. Pour une variable d'environnement, la balise est **dynamique** (valeur lue à l'envoi) ; le bouton « T » copie la valeur actuelle en **texte fixe**.

### 4.3 Insérer une donnée et ses options

Une donnée insérée est une balise bleue dans le corps. Un double-clic ouvre ses options :

- **Affichage** : la valeur, ou le libellé du champ.
- **Format** : nombre (décimales, ou modèle libre comme `#,##0.00 €` ou `000000`), montant (devise, décimales), date, date et heure (formats proposés ou modèle libre, par exemple `dd/MM/yyyy`), oui / non (libellés choisis).
- **Valeur si vide** : un texte de remplacement. Le réglage général du template s'applique ensuite.

### 4.4 Mise en forme

Le panneau de mise en forme se replie en rail : un seul panneau latéral est ouvert à la fois.

- **Texte** : gras, italique, souligné, barré, couleurs du texte et du fond, police, taille libre en px, exposant, indice, espacement des lettres, casse. La mise en forme d'une balise s'applique à toute sa valeur.
- **Styles** : 7 styles prêts (titre, sous-titre, accroche, texte, étiquette, note, mention légale) et des styles du template créés à partir d'un paragraphe.
- **Paragraphes et listes** : interligne, espaces avant et après, retraits, listes à puces ou numérotées, sous-listes (Tab et Maj+Tab), motifs (barre, info, succès, attention, erreur, citation) et séparateurs.
- **Tableaux de mise en page** : insertion (lignes × colonnes), fusion et scission de cellules, alignement, fond, bordures, styles de tableau, tableaux imbriqués.
- **Images** : collées (Ctrl+V), déposées ou choisies. Elles sont intégrées au message et réduites à 800 px de large (les GIF sont conservés) ; formats PNG, JPEG, GIF et WebP. Un clic sur l'image règle largeur, hauteur et habillage du texte.
- **Bannière** : une image de 600 px ajoutée à la fin du message, avec position et lien facultatif.
- **Arrière-plan** : une couleur et / ou une image derrière tout le message, avec largeur, hauteur minimale, position, marge intérieure et visibilité de 10 à 100 %.
- **Blocs prêts** : deux colonnes, trois colonnes, encadré promotion, pied de page avec mentions légales.

### 4.5 Conditions Si / Sinon si / Sinon

Le bouton Condition ouvre une fenêtre « Afficher si toutes (ou au moins une) des règles sont vraies » ; elle insère un bloc avec une partie **Alors**, des parties **Sinon si** (bouton « + Sinon si ») et une partie **Sinon**. Chaque partie est un texte éditable. L'aperçu évalue Alors, puis chaque Sinon si dans l'ordre, puis Sinon.

Une règle compare une donnée à une valeur : `est égal à`, `est différent de`, `est supérieur (ou égal) à`, `est inférieur (ou égal) à`, `contient`, `ne contient pas`, `commence par`, `est dans la liste`, `n'est pas dans la liste`, `est vide`, `n'est pas vide`. Pour un tableau : `a au moins une ligne`, `n'a aucune ligne`. Les opérateurs proposés dépendent du type du champ (texte, nombre, montant, date, choix, oui / non). Plusieurs règles se combinent en **ET** ou en **OU**.

Une comparaison avec une donnée vide est fausse, sauf `est vide`, `est différent de`, `n'est pas dans la liste` et `ne contient pas`.

### 4.6 Tableaux dynamiques

Un tableau dynamique affiche les lignes liées à la fiche (les opportunités d'un compte, les tâches d'un contact, les produits d'une opportunité…).

| Onglet | Réglages |
| --- | --- |
| Source | Les lignes à afficher, choisies dans une liste, et le nom du tableau. Deux origines : **Enfants de l'enregistrement** (les fiches liées à la fiche du template) ou **Enfants d'un parent** (les fiches liées à une fiche que la fiche du template référence) |
| Colonnes | Champs, titre, alignement, format et ordre ; champs d'une fiche liée, sur **2 niveaux** au plus |
| Lignes | **Filtre** (mêmes règles que les conditions), **tri** sur 3 critères au plus, limite de lignes, texte ou rien si le tableau est vide |
| Groupe | **Regroupement** par un champ, avec sous-totaux, et **total général** |
| Style | 8 styles prêts, couleur d'accent, en-tête coloré, bordures, première colonne en gras, lignes alternées |

Exemple « enfants d'un parent » : un template sur les transactions peut lister les opportunités du contact de la transaction. On choisit alors **Enfants d'un parent**, le champ de recherche à suivre (ici le contact), puis la relation des opportunités. Si ce champ est vide sur la fiche, le tableau reste vide et l'onglet Test le signale.

### 4.7 Liens dynamiques et boutons d'action

Un lien a un texte et une adresse composés d'une suite de morceaux, **texte fixe** ou **donnée**, dans l'ordre voulu. Les adresses acceptent seulement `https`, `http`, `mailto` et `tel`. Un lien peut s'ouvrir dans un nouvel onglet ou s'afficher comme **bouton** : fond, couleur, rayon, taille et pleine largeur. Un bouton reste compatible avec Outlook.

### 4.8 L'onglet Test

L'onglet Test calcule le message sans rien envoyer ni enregistrer. On choisit une fiche avec « Choisir dans une vue… », on renseigne les paramètres du template, puis l'aperçu affiche destinataires, objet et corps.

![L'onglet Test : la fiche d'essai et les paramètres du template](docs/img/crm-editor-test.fr.png)

Limites de l'aperçu : les appels à des API externes ne sont pas exécutés (valeur vide, signalée) ; un champ du template absent de la fiche est ignoré et signalé. L'aperçu s'affiche dans une zone isolée, sans script.

## 5. Les paramètres : demander une valeur à l'utilisateur

### 5.1 À quoi ça sert

Un message type a souvent une partie qui change à chaque envoi : la formule proposée, la remise accordée, une date de validité, un mot personnel. Plutôt que de modifier le template à chaque fois, on déclare un **paramètre**. Au moment où l'utilisateur **appelle le template** depuis une fiche, le sélecteur lui demande la valeur, la **vérifie**, et le message s'écrit avec elle : l'aperçu se met à jour pendant la saisie.

Le cheminement d'un paramètre tient en trois temps :

1. **On le déclare** sur le template (onglet Parameters) : un nom, un type, une règle.
2. **On l'utilise** dans le message, comme n'importe quelle donnée (objet, texte, condition).
3. **L'utilisateur le renseigne** à l'appel du template, dans l'étape Vérifier du sélecteur.

L'exemple de toute cette partie est le template **Opportunité – Proposition personnalisée (paramètres)**, qui demande quatre valeurs : la formule, la remise, la date de validité et un message personnel.

### 5.2 Déclarer un paramètre

Sur le formulaire du template, l'onglet **Parameters** liste ses paramètres : l'ordre d'affichage, le libellé, la clé, le type et le caractère obligatoire.

![L'onglet Parameters du template : quatre paramètres](docs/img/crm-params-list.fr.png)

Un clic sur un paramètre l'ouvre ; **New Template Parameter** en ajoute un.

![Le paramètre Formule : un choix obligatoire entre trois options](docs/img/crm-param-form.fr.png)

| Réglage | Rôle |
| --- | --- |
| Label | Le libellé affiché à l'utilisateur, par exemple « Formule » |
| Key | Un nom court sans espace, en minuscules (lettres, chiffres et `_`) : `offer`, `discount`. C'est lui qui relie le paramètre au message |
| Type | Ce que l'utilisateur saisit (voir 5.3) |
| Required | Si « Yes », le message n'est pas créé tant que la valeur manque |
| Order | La place du champ dans le sélecteur : 10, 20, 30… |
| Choices | Pour un choix : les options proposées, saisies une à une (puis Add) ; pour stocker une valeur différente du libellé, saisir `valeur\|libellé` |
| Lignes, Min, Max, avec heure, dates autorisées | Selon le type : taille de la zone de texte, bornes d'un nombre ou d'un montant, heure d'une date, dates permises |
| Aide | Un texte affiché sous le champ |

Il n'y a pas de valeur par défaut : le champ part vide, sauf si le sélecteur est appelé avec une valeur (voir 7.6).

### 5.3 Les types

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
| Date | Date, avec ou sans heure | Dates autorisées : toutes, aujourd'hui ou après, après aujourd'hui, aujourd'hui ou avant, avant aujourd'hui |
| Choix | Une option | Libellé affiché, valeur stockée |
| Choix multiples | Plusieurs options | Cases à cocher |
| Recherche | Un enregistrement d'une liste | Voir 5.7 |

### 5.4 Utiliser un paramètre dans le message

Dans l'éditeur, les paramètres du template forment un groupe **Paramètres** dans l'arbre Données, avec leur type et la mention **utilisé** dès qu'ils figurent dans le message. On les insère comme n'importe quelle donnée, avec **+**.

![L'arbre Données : le groupe Paramètres, avec les quatre valeurs déjà utilisées](docs/img/crm-editor.fr.png)

Dans l'exemple, l'objet du message est « Votre proposition **[Formule]** – **[Sujet]** » : le paramètre Formule se glisse dans l'objet comme un champ de la fiche. On peut aussi :

- **l'insérer dans le texte**, avec un format et une valeur si vide : « dans la formule **[Formule]** » ;
- **le tester dans une condition**, avec tous les types d'opérateurs, y compris `est vide` et `n'est pas vide` pour un paramètre non rempli : « Si **Message personnel** n'est pas vide, alors afficher le message personnel » ; « Si **Remise (%)** n'est pas vide, alors afficher « Remise accordée : [Remise] % » ».

Le formulaire du template montre ces conditions dans son aperçu : le bloc « Message personnel » ne s'affichera que s'il est rempli, le bloc « Remise accordée » que si une remise est saisie.

![L'aperçu du template : des conditions qui testent les paramètres](docs/img/crm-form-preview.fr.png)

### 5.5 Le paramètre à l'appel du template

C'est le moment où l'utilisateur clique sur le bouton « Email template » d'une opportunité et choisit **Proposition personnalisée (paramètres)**. Le sélecteur passe à l'étape **Vérifier** : le template et ses **paramètres** à gauche, l'**aperçu du message** à droite.

**Au départ, les valeurs obligatoires manquent.** L'aperçu n'affiche pas encore le message : il indique « Pour afficher le message : Formule est obligatoire · Valable jusqu'au est obligatoire », et le bouton **Créer l'e-mail** reste grisé. Sous chaque champ, la règle est visible d'avance : « La valeur doit être comprise entre 0 et 30 », « La date doit être après aujourd'hui ».

![L'étape Vérifier : les paramètres obligatoires manquent, le message n'est pas encore affiché](docs/img/crm-picker-empty.fr.png)

**Dès qu'une valeur est saisie, le message se calcule.** Ici : la formule **Pro**, une remise de 10 %, une validité au 15/12/2026 et un message personnel. L'objet devient « Votre proposition **Pro** – KSGA-TEST O1 » et le corps dit « dans la formule **Pro** » : la valeur saisie à gauche est exactement celle qui s'écrit dans le message à droite.

![La formule Pro : le paramètre apparaît dans l'objet et dans le texte](docs/img/crm-picker-pro.fr.png)

**Changer la valeur change le message.** En passant la formule à **Premium**, l'objet et le texte se mettent à jour sans autre action :

![La formule Premium : l'aperçu se recalcule tout de suite](docs/img/crm-picker-premium.fr.png)

Quand tout est renseigné, la barre du bas passe de « Pour continuer : … est obligatoire » à « Un brouillon est créé puis ouvert. Rien n'est envoyé. », et **Créer l'e-mail** devient actif. Le brouillon contient le message tel qu'on l'a vu dans l'aperçu.

La même saisie existe dans l'éditeur, à l'onglet Test (voir 4.8) : l'auteur voit exactement ce que verra l'utilisateur, sans créer d'e-mail.

### 5.6 Les règles de saisie

L'utilisateur voit d'avance les règles de chaque champ, puis les erreurs de saisie : valeur hors bornes, date interdite, champ obligatoire vide. Tant qu'une règle n'est pas respectée, le message ne s'affiche pas et la création est bloquée : on ne crée jamais un e-mail avec une valeur invalide.

### 5.7 Le paramètre de type Recherche

Un paramètre de type Recherche fait **choisir une fiche** à l'utilisateur : par exemple un collègue invité ou un contact sponsor. On règle la liste de fiches proposées, une **vue** qui les filtre (vide : toutes) et le **nombre maximal** proposé (50 par défaut). La fiche choisie se comporte comme la fiche principale : dans l'arbre Données, elle a ses propres champs et relations, et on peut insérer son nom ou l'un de ses champs.

### 5.8 Les templates à paramètres de l'exemple

| Template | Paramètres |
| --- | --- |
| Opportunité – Proposition personnalisée | Formule (choix, obligatoire), remise en % (décimal de 0 à 30), valable jusqu'au (date après aujourd'hui, obligatoire), message personnel (texte de 4 lignes) |
| Contact – Invitation à un événement | Nom de l'événement (texte), date et heure (à partir d'aujourd'hui), lieu (choix), nombre de places (entier de 1 à 10), collègue invité (recherche de contact avec fonction et e-mail) |
| Compte – Compte rendu de réunion | Date de la réunion (jusqu'à aujourd'hui), résumé (texte de 6 lignes), budget évoqué (montant de 0 à 1 000 000), contact sponsor (recherche de contact), prochaine étape (texte) |
| Opportunité – Relance personnalisée | Ton du message (cordial ou ferme), réponse souhaitée avant le (date après aujourd'hui), téléphone de rappel, lien vers la proposition (adresse web) |
| Contact – Compte rendu de rendez-vous | Date du rendez-vous (jusqu'à aujourd'hui), résumé des échanges, société concernée (recherche), budget évoqué (montant), prochaine relance (date après aujourd'hui), prochaine étape |
| Contact – Présentation d'un collègue | Collègue à présenter (recherche, obligatoire), motif de la mise en relation, premier échange proposé (date), mode de contact (choix) |
| Contact – Relance pour un document | Nom du document, date de retour souhaitée (après aujourd'hui), ton du message (choix), lien du document (adresse web), téléphone de rappel |

## 6. Le mode d'un template

Le mode, réglé sur le template, décide de ce que fait le clic dans le sélecteur.

| Mode | Ce que voit l'utilisateur |
| --- | --- |
| **Create** | Dans le sélecteur avancé, un clic sur le template crée le brouillon et l'ouvre tout de suite. S'il y a des paramètres à saisir, l'étape Vérifier s'affiche d'abord. Dans le sélecteur simple, le clic sur **Créer l'e-mail** reste nécessaire |
| **Check and create** (défaut) | L'étape Vérifier : paramètres, aperçu et destinataires. Le bouton Créer l'e-mail crée puis ouvre le brouillon |
| **Check, create and send** | Même étape Vérifier, puis deux boutons : Créer le brouillon seulement et Créer et envoyer. L'envoi demande une confirmation : « Envoyer maintenant à n destinataire(s) » et **Oui, envoyer** |

Pour le mode d'envoi :

- si l'envoi n'est pas autorisé dans Settings (voir 9), seul le brouillon est créé et le sélecteur l'indique ;
- sans destinataire, l'envoi est impossible ;
- si l'envoi échoue, le brouillon reste créé et le message d'erreur s'affiche ;
- à la fin, l'écran Terminé annonce « E-mail envoyé » ou « Brouillon créé » avec Ouvrir l'e-mail et Fermer.

## 7. Le bouton « Email template »

Un bouton est une **action de la barre de commandes** d'une fiche, pour une application (ici Sales Hub). Il ouvre le sélecteur sur la fiche affichée, ou crée directement l'e-mail d'un template précis. Seuls les types de fiche qui ont des templates sont proposés. Les boutons se gèrent depuis **Settings**, dans la section « Boutons Email template » : liste (icône, fiche, application, tags ou template, action, règle), Modifier, Retirer et Ajouter un bouton.

Chaque bouton a son libellé et ses **tags** : le bouton « Customer outreach » ne propose que les templates portant le tag Client, « Internal email » ceux qui portent le tag Interne, « Email template » tous les templates. Un même type de fiche peut donc porter plusieurs boutons, comme on le voit dans la barre de commandes d'une opportunité (partie 1).

### 7.1 Créer un bouton

La fenêtre d'ajout suit quatre étapes :

1. **Fiche et application** : les types de fiche qui ont des templates, avec leur nombre ; l'application dont la barre est concernée.
2. **Aspect et contenu** : libellé, **titre et sous-titre de l'infobulle** (affichés au survol ; titre vide : le libellé), **tags** (saisie libre séparée par `|`, ou puces tirées des templates de la fiche ; vide : tous les templates), **template** et **action** (voir 7.2), **icône**.
3. **Position** : la barre de commandes réelle du formulaire s'affiche. On **fait glisser le bouton orange** à l'endroit voulu, ou on utilise les flèches.
4. **Règle d'accès** (facultatif) : voir 7.4.

![La fenêtre d'ajout d'un bouton : tags, template, action et icône](docs/img/et-dialog.fr.png)

**Icônes.** Trois possibilités : la galerie de 22 icônes de la solution, une **ressource web image** (SVG ou PNG) de l'organisation, ou l'**import d'un fichier SVG** (200 Ko au plus).

### 7.2 Un template précis et son action

La liste **Template** laisse le choix à l'utilisateur (« Choisi dans la liste à chaque clic ») ou impose un template. Avec un template imposé, on choisit l'**action** :

| Action | Ce qui se passe au clic |
| --- | --- |
| **Créer l'e-mail et l'ouvrir** | Le brouillon est créé puis ouvert, sans passer par le sélecteur |
| **Envoyer directement et afficher le résultat** | L'e-mail est créé et **envoyé sans demande de confirmation**, puis le résultat s'affiche. Cela suppose que l'envoi est autorisé dans Settings, que l'e-mail est créé dans le CRM et qu'il y a au moins un destinataire ; sinon une petite fenêtre s'ouvre |
| **Ouvrir le sélecteur** | Le sélecteur s'ouvre sur ce template, sans liste |

Si le template a des paramètres à saisir, une petite fenêtre les demande, puis l'action est faite.

### 7.3 Modifier et retirer

**Modifier** rouvre la fenêtre : la fiche et l'application sont fixes ; le reste se change. Les paramètres fournis par le bouton à un template sont conservés. **Retirer** supprime le bouton.

### 7.4 La règle d'accès

Un bouton moderne ne peut pas être masqué ou grisé : il reste toujours visible. La règle est donc évaluée **au clic**, par une fonction JavaScript que vous écrivez : elle renvoie `true` si le template peut s'ouvrir, sinon un **texte d'erreur** qui s'affiche à l'utilisateur.

1. Écrire une fonction dans une ressource web JavaScript, avec le contexte du formulaire en argument.
2. La choisir dans la fenêtre (ressource web, puis nom complet de la fonction).
3. La fonction renvoie `true` (l'action se poursuit) ou un texte (l'erreur affichée à l'utilisateur, rien ne s'ouvre).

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

### 7.5 Publication : quand faut-il attendre ?

| Ce que vous changez | Prise en compte |
| --- | --- |
| Tags, template, action, règle | **Au clic suivant**, sans publication |
| Libellé, infobulle, icône, position, nouveau bouton, retrait | Après **publication** : 1 à 2 minutes, puis recharger l'application (Ctrl+F5) |

L'écran attend la fin de la publication et l'indique.

### 7.6 Appeler le sélecteur depuis votre propre code

Pour écrire vos propres règles (un bouton personnalisé, un script de formulaire…), appelez directement la fonction du sélecteur : il suffit de lui passer les informations de la fiche.

```javascript
Ksga.EmailTemplate.Selector.open({
    entity: "opportunity",
    id: formContext.data.entity.getId(),
    categories: ["Client"],
    params: { discount: "10" }
});
```

| Information | Rôle |
| --- | --- |
| `entity` | Le type de la fiche (obligatoire) : `contact`, `account`, `opportunity`… |
| `id` | L'identifiant de la fiche (obligatoire) |
| `categories` | Facultatif : liste de **tags** ; seuls les templates qui en portent un sont proposés |
| `templateId` | Facultatif : impose un template, la liste est sautée |
| `action` | Facultatif, avec `templateId` : `"open"` (créer et ouvrir) ou `"send"` (envoyer directement) |
| `params` | Facultatif : valeurs de paramètres déjà remplies, par clé de paramètre (voir 5.2) ; l'utilisateur ne les saisit plus |

Pour un bouton de formulaire, `Ksga.EmailTemplate.Selector.openFromForm(PrimaryControl, tags, templateId, paramsJson, ruleWebResource, ruleFunction, action)` prend la fiche du formulaire : `tags` est un texte séparé par `|` (`"Client|Offre"`), et `paramsJson` un texte du type `{"discount":"10","partner":"@parentaccountid"}` où une valeur `@colonne` est lue sur la fiche affichée. La ressource web `ksga_EmailTemplateButton.js` doit être chargée sur la page.

## 8. Créer un e-mail depuis une fiche

Le sélecteur s'ouvre depuis le bouton Email template de la barre de commandes. Il reçoit la fiche affichée ; rien n'est écrit en dur pour un type de fiche. Deux présentations existent, au choix dans Settings (voir 9).

### 8.1 Le sélecteur avancé

1. **Choisir** : la liste des templates actifs de la fiche, **groupés par catégorie** et triés par ordre, avec leur description et le badge de mode (« Crée l'e-mail », « Aperçu, puis création », « Aperçu, création et envoi »). Une recherche porte sur le nom, la description et la catégorie. Si le bouton porte des tags, seuls les templates correspondants sont proposés. S'il n'en reste qu'un, il est ouvert d'avance, mais rien n'est créé avant un clic.
2. **Vérifier** : le template et ses paramètres à gauche, l'aperçu à droite avec À, Cc, Cci et Objet. L'aperçu se recalcule à chaque saisie (voir 5.5). La barre du bas dit ce qui va se passer.
3. **Terminé** : le résultat et l'ouverture de l'e-mail.

![Le sélecteur avancé sur une opportunité : les templates groupés par catégorie](docs/img/et-selector.fr.png)

![L'étape Vérifier d'un template à paramètres, avec l'aperçu du message](docs/img/et-check.fr.png)

### 8.2 Le sélecteur simple

Une petite fenêtre : un **menu déroulant** groupé par catégorie, puis, une fois le template choisi, sa description, ses paramètres, le destinataire (« À ») et la barre d'action. Il n'y a pas d'aperçu du message. Les boutons à template imposé avec une action utilisent toujours cette petite fenêtre.

![Le sélecteur simple : le template choisi, ses paramètres et la barre d'action](docs/img/et-selector-simple.fr.png)

### 8.3 Ce qui est créé

Selon les réglages (voir 9) : une activité e-mail Dynamics en **brouillon**, liée à la fiche (champ « Concerne »), avec l'utilisateur comme expéditeur et les destinataires résolus ; ou un **brouillon Outlook**. Le brouillon Dynamics s'ouvre et le sélecteur se ferme.

![Le brouillon créé dans Dynamics](docs/img/et-draft.fr.png)

## 9. Les réglages de l'application (Settings)

L'entrée **Settings** de l'application KSGA Email Templates (l'écran s'intitule « Paramètres ») est l'unique emplacement de réglage de la solution. Ces réglages valent pour tous les templates et ne sont pas à confondre avec les paramètres d'un template (partie 5).

![L'écran Settings : où créer l'e-mail, envoi et type de sélecteur](docs/img/et-settings.fr.png)

| Réglage | Effet |
| --- | --- |
| **Où créer l'e-mail** | E-mail du CRM (activité e-mail en brouillon, par défaut), **Lien Outlook** (aucune connexion à configurer, voir 10), Brouillon Outlook, ou Les deux (CRM et brouillon Outlook) au choix de l'utilisateur. Avec « Les deux » ou « Lien Outlook », la création directe d'un template en mode Create est désactivée |
| **Connexion Microsoft** | Authentification unique (par défaut) ou fenêtre de connexion. Ce choix concerne la connexion à Microsoft Graph, pas la destination. Affiché seulement pour « Brouillon Outlook » et « Les deux » |
| **Identifiant de l'application et tenant** | L'application Microsoft Entra utilisée pour les brouillons Outlook (voir 10) |
| **Autoriser l'envoi** | Interrupteur général, **désactivé par défaut**. Désactivé, les templates en mode envoi ne créent que le brouillon |
| **Type de sélecteur** | **Avancé** (défaut) : liste groupée par catégorie puis vérification avec aperçu. **Simple** : petite fenêtre avec un menu déroulant, sans aperçu (voir 8) |
| **Tester la connexion** | Trois contrôles : application renseignée, connexion Microsoft, boîte Outlook accessible (droit d'écrire des brouillons) |

Laisser l'envoi désactivé dans les environnements de développement et de test. Plus bas dans l'écran, la section « Boutons Email template » gère les boutons (partie 7).

## 10. Outlook : lien ou brouillon

**Lien Outlook (le plus simple).** Le bouton « Ouvrir dans Outlook » ouvre un nouveau message dans Outlook sur le web (compte professionnel), déjà rempli avec les destinataires, l'objet et le texte. Aucune inscription Microsoft Entra, aucun tenant, aucune connexion à configurer : l'utilisateur doit simplement être connecté à Microsoft 365 et avoir une boîte aux lettres Exchange Online (une licence qui inclut la messagerie). Le texte est envoyé en texte brut : les tableaux, couleurs, boutons et images ne sont pas repris.

**Brouillon Outlook (Microsoft Graph).** Le brouillon Outlook se crée directement dans la boîte de l'utilisateur, par Microsoft Graph. Il demande une inscription d'application dans Microsoft Entra, à faire une seule fois :

1. Dans le portail Microsoft Entra, Inscriptions d'applications, Nouvelle inscription, comptes de cet annuaire, plateforme **Application monopage (SPA)**.
2. Ajouter comme URI de redirection l'adresse affichée dans Settings.
3. Autorisations d'API, Microsoft Graph, **déléguées** : `Mail.ReadWrite` et `User.Read`. Accorder le consentement pour l'organisation.
4. Copier l'**identifiant d'application (client)** dans Settings, avec le tenant (`organizations` par défaut pour tout compte professionnel), enregistrer, puis tester la connexion.

Le brouillon s'ouvre dans Outlook sur le web. Les images y deviennent des pièces jointes en ligne. Ce brouillon est dans la boîte Outlook : il n'est pas une activité e-mail de Dynamics et n'a pas de « Concerne ».

**Connexion.** En authentification unique, l'éditeur utilise le jeton en cache, puis une connexion silencieuse avec la session Microsoft de Dynamics, et n'ouvre une fenêtre que si Microsoft l'exige. Si le consentement des utilisateurs est interdit dans le tenant, un administrateur doit l'accorder une fois. Si les cookies tiers sont bloqués, la connexion passe par la fenêtre.

## 11. Créer un e-mail sans l'interface (Power Automate, plugin)

La solution fournit l'action **`ksga_CreateEmailFromTemplate`** (Custom API Dataverse). Elle crée l'e-mail d'un template pour un enregistrement, avec le même calcul que le sélecteur, et renvoie l'identifiant de l'e-mail. Elle sert dans un flux Power Automate, un plugin ou un appel à l'API Web.

| Entrée | Obligatoire | Rôle |
| --- | --- | --- |
| `EntityName` | oui | Nom logique du type de fiche (`contact`) |
| `EntityId` | oui | La fiche concernée ; elle devient le « Concerne » de l'e-mail |
| `TemplateId` | oui | Le template : actif et fait pour ce type de fiche |
| `Send` | non (non) | Oui : l'e-mail est envoyé après sa création |
| `Parameters` | non | Les valeurs des paramètres, en JSON : `{"offer":"pro","discount":"10"}` |
| `To`, `Cc`, `Bcc` | non | Adresses séparées par `;`, `,` ou un retour à la ligne, ajoutées à l'e-mail |

La sortie est `EmailId`.

**Destinataires.** Ceux du template sont calculés d'abord ; les adresses de `To`, `Cc` et `Bcc` sont ensuite ajoutées, sauf si elles figurent déjà dans l'e-mail (À, Cc ou Cci, sans tenir compte des majuscules). Une adresse mal formée fait échouer l'appel avant toute création.

**Paramètres.** Les clés sont celles des paramètres du template. Un nombre s'écrit `12.5`, une date `AAAA-MM-JJ` (avec heure : `AAAA-MM-JJThh:mm`), un choix par sa valeur, des choix multiples par des valeurs séparées par `;`, une recherche par l'identifiant de la fiche. Les règles du template s'appliquent, et une clé inconnue est refusée.

**Envoi.** `Send` = oui envoie réellement, avec la boîte de l'utilisateur qui appelle. Le réglage « Autoriser l'envoi » de Settings ne concerne que le sélecteur : ici, c'est l'appelant qui décide. Sans destinataire, rien n'est créé. Si l'envoi échoue, le brouillon reste et son identifiant figure dans le message d'erreur. Le mode du template n'a pas d'effet.

**Droits.** L'action s'exécute avec les droits de l'appelant : lire les templates et leurs paramètres ainsi que les données utilisées, et créer des e-mails.

**Power Automate** : action Dataverse « Effectuer une action non liée », nom `ksga_CreateEmailFromTemplate`, puis renseigner les entrées.

**Plugin C#** :

```csharp
var request = new OrganizationRequest("ksga_CreateEmailFromTemplate")
{
    ["EntityName"] = "contact",
    ["EntityId"] = contactId,
    ["TemplateId"] = templateId,
    ["Send"] = false,
    ["Cc"] = "equipe@exemple.fr",
    ["Parameters"] = "{\"offer\":\"pro\"}",
};
var emailId = (Guid)service.Execute(request)["EmailId"];
```

**API Web** : `POST /api/data/v9.2/ksga_CreateEmailFromTemplate` avec les mêmes noms en JSON.

## 12. Copier des templates d'un environnement à un autre

Vous avez préparé vos templates dans un environnement de développement et vous voulez les retrouver en test ou en production ? Plutôt que de tout recréer à la main, copiez-les : l'application exporte les templates (avec leurs paramètres) dans un fichier, que vous importez dans l'autre environnement.

### Exporter

1. Dans la liste **Email Templates**, sélectionnez un ou plusieurs templates. Le bouton **Export** apparaît dans la barre de commandes.

![Liste avec le bouton Export](docs/img/crm-transfer-list-export.fr.png)

2. Une fenêtre s'ouvre sur l'onglet **Exporter**. Vos templates sont déjà cochés ; ajustez la sélection si besoin.
3. Cliquez sur **Copier** ou **Télécharger** pour récupérer le fichier.

![Onglet Exporter](docs/img/crm-transfer-export.fr.png)

### Importer

1. Connectez-vous à l'environnement de destination. Dans la liste **Email Templates**, ne sélectionnez rien : le bouton **Import** apparaît.

![Liste avec le bouton Import](docs/img/crm-transfer-list-import.fr.png)

2. Choisissez le fichier, puis cliquez sur **Analyser**. **Rien n'est écrit à cette étape** : l'application compare le fichier avec l'environnement et indique, pour chaque template et chaque paramètre :

| Résultat | Signification |
|---|---|
| **Créer** | Le template n'existe pas encore dans cet environnement. |
| **Modifier** | Il existe déjà ; les éléments qui changent sont listés. |
| **Identique** | Rien à faire. |
| **Erreur** | Ce template ne sera pas importé (par exemple, sa table n'existe pas dans cet environnement). |

Les **avertissements** signalent un élément absent de l'environnement (un champ, une relation, une variable d'environnement, une vue). Le template est importé, mais vérifiez-le ensuite dans l'éditeur.

![Analyse avant import](docs/img/crm-transfer-analysis.fr.png)

3. Cochez la case de confirmation, qui rappelle l'environnement de destination, puis cliquez sur **Importer**.
4. Le journal détaille chaque étape (templates, paramètres, état actif ou inactif). Utilisez **Copier le journal** pour le conserver.

![Journal de l'import](docs/img/crm-transfer-log.fr.png)

### Bon à savoir

- Réimporter le même fichier met simplement à jour les templates : il n'y a pas de doublon.
- L'import **ne supprime jamais** rien : un template ou un paramètre absent du fichier reste en place.
- Un template en erreur est ignoré ; les autres sont importés normalement.
- La table du template doit exister dans l'environnement de destination, et vous devez avoir le droit de créer et modifier des templates.
- Les onglets **Exporter** et **Importer** sont accessibles depuis les deux boutons, quelle que soit la page d'où vous partez.

## 13. Exemples guidés

Les trois premiers exemples reprennent la démo : un template livré, une fiche fictive et le message calculé par le moteur de l'éditeur. Les adresses sont fictives.

### 13.1 Contact : suite à un échange téléphonique

**Template.** Contact – Suite à notre échange téléphonique (catégorie Suivi client, tags Client et Suivi, mode Check and create) : un compte rendu d'appel avec un tableau d'actions fixes, un **tableau dynamique** des tâches ouvertes du contact (filtre sur l'état ouvert, tri par échéance) et des conditions Si / Sinon si / Sinon qui choisissent le moyen de rappel selon les coordonnées connues (mobile, téléphone fixe ou aucun).

**Données.** Contact Heriberto Nathan, directeur commercial chez Fabrikam, Inc., avec un téléphone fixe et un mobile ; deux tâches ouvertes et une tâche terminée. L'utilisateur connecté est Camille Durand.

**Résultat.**

- À : `heriberto.nathan@fabrikam.example` ; Cc : le propriétaire ; objet : « Suite à notre échange – Heriberto Nathan ».
- Le tableau des tâches ne montre que les deux tâches ouvertes, triées par échéance, avec date, priorité et statut formatés.
- Comme le contact a un mobile, la condition écrit « Je vous rappelle sur votre mobile (+33 6 11 22 33 44) » ; pour un contact sans mobile ni téléphone, la branche Sinon demande de communiquer un numéro en répondant au message.

![Le sélecteur sur un contact : aperçu du message calculé](docs/img/et-ex1.fr.png)

### 13.2 Compte : revue trimestrielle

**Template.** Compte – Revue trimestrielle des opportunités (catégorie Suivi client, tags Client et Suivi) : chiffres clés, opportunités **regroupées par statut** avec sous-totaux et total général, demandes de support ouvertes regroupées par priorité, et un paragraphe qui dépend du chiffre d'affaires.

**Données.** Compte Fabrikam, Inc. : 6 200 000 € de chiffre d'affaires, 320 salariés, à Lyon ; trois opportunités (une gagnée, deux en cours) et trois demandes de support (deux ouvertes).

**Résultat.**

- Objet : « Revue trimestrielle – Fabrikam, Inc. » ; destinataire : le contact principal.
- Le tableau des projets montre le groupe « Gagnée » (9 000 €), le groupe « En cours » (sous-total 50 500 €) et le **total général de 59 500 €**, montants et dates dans les formats du template.
- Les demandes ouvertes sont groupées par priorité (Haute, puis Normale) ; la demande résolue est filtrée.
- À partir de 1 000 000 € de chiffre d'affaires, la condition ajoute un comité de pilotage semestriel (Trey Research, avec 2 400 000 €, le reçoit aussi) ; en dessous, ce paragraphe disparaît.

![Le sélecteur sur un compte : opportunités regroupées et total général](docs/img/et-ex2.fr.png)

### 13.3 Opportunité : proposition personnalisée (paramètres)

**Template.** Opportunité – Proposition personnalisée (catégorie Offres, tags Client et Offre) : quatre paramètres demandés à l'utilisateur, utilisés dans l'objet, dans le texte et dans des conditions sur la formule choisie (voir la partie 5).

**Données et valeurs.** Opportunité « 10 Airpot XL Coffee Makers for Alpine Ski House » (54 000 €, clôture le 29/01/2027). L'utilisateur choisit la formule **Pro**, une remise de **10** (entre 0 et 30), une validité au 31/12/2026 (après aujourd'hui) et un message personnel.

**Résultat.**

- Objet : « Votre proposition Pro – 10 Airpot XL Coffee Makers for Alpine Ski House » ; À : le contact de l'opportunité.
- Le message personnel apparaît sous la formule seulement s'il est rempli.
- Le bloc « Remise accordée : 10,0 % » n'apparaît que si une remise est saisie ; la description de la formule vient d'une condition sur la formule choisie.
- Un bouton de lien dynamique « Valider la proposition » ferme le message.

![Le sélecteur sur une opportunité : paramètres préremplis et aperçu](docs/img/et-ex3.fr.png)

### 13.4 Contact : invitation à un webinaire

**Template.** Contact – Invitation à notre prochain webinaire (catégorie Marketing, tags Client et Marketing) : un arrière-plan de message, une bannière, des cartes de chiffres (date, heure, durée), un programme en quatre étapes, un bouton d'inscription et une mention légale ; une condition adapte une phrase à la fonction du contact.

**Résultat pour Heriberto Nathan** (directeur commercial) : objet « Heriberto, vous êtes invité(e) à notre webinaire », et la phrase « Pour vous, commercial(e) : une session dédiée aux relances et au suivi du pipeline ». Un contact à une autre fonction reçoit une autre phrase.

![Invitation à un webinaire : bannière, cartes et programme](docs/img/et-res1.fr.png)

### 13.5 Compte : renouvellement de contrat

**Template.** Compte – Renouvellement de contrat (catégorie Suivi client, tags Client et Relance) : un bandeau, un **comparatif fixe en trois options** dont chaque ligne porte un bouton d'action, et un tableau dynamique des projets en cours, présent seulement si le compte en a (condition « a au moins une ligne »).

**Résultat pour Fabrikam, Inc.** : trois options avec leurs boutons, puis les deux projets en cours (32 000 € et 18 500 €) et le total général de 50 500 €.

![Renouvellement : trois options avec boutons et projets en cours](docs/img/et-res2.fr.png)

### 13.6 Opportunité : clôture d'une affaire perdue

**Template.** Opportunité – Clôture : affaire perdue (catégorie Clôture, tags Client et Suivi) : un message courtois, un **sondage en un clic** (un bouton par raison) et un ton qui dépend de l'enjeu.

**Résultat pour « 10 Airpot XL Coffee Makers for Alpine Ski House »** : l'enjeu étant important, le message ajoute « votre retour nous serait particulièrement précieux », puis propose les quatre raisons (le prix, les délais, un autre fournisseur, le besoin a changé).

![Affaire perdue : sondage en un clic](docs/img/et-res3.fr.png)

Le bas de la page de démo présente le résultat de chacun des templates livrés, pour la fiche choisie.

## 14. Bon à savoir

### Compatibilité avec Outlook

Les messageries n'affichent qu'une partie des mises en forme : l'éditeur n'écrit que ce qu'elles acceptent. Ce qui se dégrade proprement : les coins arrondis (carrés dans Outlook pour Windows), la casse et l'espacement des lettres selon la version. Les images collées dans le message ne s'affichent pas dans Outlook pour Windows : utiliser plutôt une image hébergée (adresse https).

### Langue de l'interface

L'interface de l'éditeur, du sélecteur et des Settings existe en **anglais, français, espagnol, portugais et italien**. Par défaut, elle suit la langue de l'utilisateur dans Dynamics (toute autre langue donne l'anglais). Le sélecteur de langue de la barre du haut mémorise le choix. Le contenu des e-mails n'est jamais traduit.

### Limites et dépannage

| Constat | Explication et remède |
| --- | --- |
| Le bouton n'apparaît pas, ou garde son ancien libellé | La publication prend 1 à 2 minutes, puis il faut recharger par Ctrl+F5. Les caches du navigateur peuvent retarder le changement. Tags, template, action et règle s'appliquent sans publication |
| Le bouton ne se masque pas ni ne se grise | Un bouton moderne ne le permet pas avec une règle d'accès : la règle est évaluée au clic |
| Aucun e-mail n'est envoyé | L'envoi est désactivé par défaut (voir 9) ; il faut aussi que le mode du template soit Check, create and send, ou que le bouton soit réglé sur « Envoyer directement » |
| « Aucun destinataire » | L'adresse est vide pour cette fiche : renseigner la fiche, ou ajouter un destinataire fixe |
| Le brouillon refuse un destinataire | L'organisation peut refuser l'envoi à un destinataire non reconnu : l'adresse est rattachée à un contact, un utilisateur, un prospect ou un compte quand c'est possible |
| Impossible d'ajouter un bouton | Créer un bouton demande le droit de personnaliser, et la fiche doit avoir au moins un template |
| Le sélecteur ne liste rien | Aucun template actif pour cette fiche, ou aucun ne porte un tag du bouton |
| Le message ne s'affiche pas, « Pour afficher le message : … est obligatoire » | Un paramètre obligatoire n'est pas renseigné ou ne respecte pas sa règle (voir 5.5) |
| Le template est refusé à l'enregistrement | Il est trop volumineux : réduire ou remplacer les images |
| Une valeur manque dans l'aperçu | Un champ du template absent de la fiche est ignoré et signalé dans les remarques |
| La connexion Outlook échoue | Vérifier l'application Entra (type SPA, URI de redirection, autorisations déléguées) et le consentement ; en cas de cookies tiers bloqués, utiliser la fenêtre de connexion |
