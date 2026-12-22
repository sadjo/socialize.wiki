# Guide d'utilisation

Utiliser Socialize : publier, partager avec ses proches, suivre des comptes d'ici et du fédivers.

**Sommaire**

- [Premiers pas](#premiers-pas)
- [Installer l'app sur son téléphone](#installer-lapp-sur-son-téléphone)
- [Compte et réglages](#compte-et-réglages)
- [Publier](#publier)
- [Stories](#stories)
- [Diaporama](#diaporama)
- [Groupes d'abonnés](#groupes-dabonnés)
- [Fil et interactions](#fil-et-interactions)
- [Mentions, hashtags et liens](#mentions-hashtags-et-liens)
- [Suivre et être suivi](#suivre-et-être-suivi)
- [Notifications](#notifications)
- [Photothèques Immich et Synology](#photothèques-immich-et-synology)
- [Instagram](#instagram)
- [Importer son archive Instagram](#importer-son-archive-instagram)
- [Avec un compte Mastodon](#avec-un-compte-mastodon)
- [Administration](#administration) (administrateurs)

## Premiers pas

Socialize est un réseau photo et vidéo : on y publie des photos, des vidéos et des stories, on suit des comptes
et on échange avec eux par des « J'aime » et des commentaires. Il fait partie du **fédivers** : on peut suivre des
comptes Mastodon ou Pixelfed, et être suivi par eux, sans qu'ils aient besoin d'un compte ici.

### Rejoindre l'instance

Selon le choix de son administrateur, on rejoint une instance par une **invitation** (un lien reçu par e-mail ou
transmis autrement), par **inscription libre** (*Créer un compte*), ou avec un **compte Mastodon** existant
(onglet *Mastodon* de l'écran de connexion, voir [Avec un compte Mastodon](#avec-un-compte-mastodon)).

Un nouveau compte peut tout de suite suivre, aimer et commenter. **Publier** demande le droit *Publication*, accordé
par un administrateur.

### Se connecter

L'écran de connexion a deux onglets quand l'instance accepte les comptes Mastodon :

- **socialize.example**, pour un compte créé ici : l'adresse e-mail ou le nom d'utilisateur (`camille` ou `@camille`)
  et le mot de passe. *Rester connecté* garde la session ouverte 30 jours sur cet appareil ;
- **Mastodon**, pour un compte Mastodon : le serveur et le nom d'utilisateur, sans le @ (voir
  [Avec un compte Mastodon](#se-connecter-avec-mastodon)).

L'écran rouvre le dernier onglet choisi sur l'appareil.

### Plusieurs comptes

Vous pouvez rester connecté à plusieurs comptes à la fois (par exemple le vôtre et celui de votre famille, ou un
compte de cette instance et un compte Mastodon) et passer de l'un à l'autre sans retaper de mot de passe :

- *Changer de compte*, dans le menu, ouvre la liste des comptes connectés sur cet appareil ; sur téléphone, un
  appui long sur votre avatar, dans la barre du bas, l'ouvre aussi (un toucher bref mène toujours à votre profil) ;
- *Ajouter un compte* rouvre l'écran de connexion : connectez-vous à l'autre compte, le précédent reste connecté ;
- touchez un compte de la liste pour l'utiliser ; le × à côté le déconnecte, lui seul ;
- *Tout déconnecter* (à la place de *Déconnexion* dès que plusieurs comptes sont connectés) les déconnecte tous.

Jusqu'à six comptes peuvent être connectés ensemble. Un compte dont le mot de passe a changé, ou qui s'est déconnecté
depuis un autre appareil, sort de la liste : il suffit de s'y reconnecter. *Rester connecté* ne vaut que pour le compte
utilisé : à la fin de la session, seul celui-ci reste connecté.

### Mot de passe oublié

Dans l'onglet *socialize.example*, *Mot de passe oublié ?* demande l'adresse e-mail ou le nom d'utilisateur du compte,
puis envoie par e-mail un lien pour choisir un nouveau mot de passe. Ce lien est valable une heure et ne sert qu'une
fois. Pour un compte Mastodon, le mot de passe se change sur son serveur : *Mot de passe Mastodon oublié ?* y mène.

### Votre adresse dans le fédivers

Votre adresse est `@nom@votre-instance`. Donnez-la à vos proches sur Mastodon ou Pixelfed : ils la saisissent dans
leur recherche pour vous suivre.

### Installer l'application

Socialize s'installe comme une application, sans passer par un magasin d'applications : ouvrez le menu
**Installer l'app**. Selon le navigateur, un bouton **Installer maintenant** l'installe directement, ou la page montre
la procédure pas à pas, en images, pour votre téléphone (iPhone ou iPad, Android) et votre navigateur (Safari, Chrome
ou Brave). Le détail est dans [Installer l'app sur son téléphone](#installer-lapp-sur-son-téléphone).

Elle s'ouvre alors en plein écran et peut envoyer des [notifications](#sur-cet-appareil).

### Se repérer

Le **menu** (à gauche sur ordinateur, en bas et dans *Menu* sur téléphone) mène aux fils, à la recherche, au bouton
*Créer*, aux notifications, à votre profil et aux réglages. Les petits **?** à côté des titres ouvrent la partie de
cette aide qui correspond à la page.

Sur un écran large, l'icône de panneau à droite du logo (chevron **‹**) réduit le menu, et celle sous le logo
(chevron **›**) l'agrandit ; l'appareil s'en souvient. En paysage, le menu réduit ne garde que les icônes (leur nom
s'affiche au survol) ; en portrait, chaque icône garde son nom en petit dessous. Sur une tablette en portrait, le menu
est toujours réduit ; sur un iPad Pro en portrait, le réduire fait apparaître la colonne des suggestions à côté du fil.

## Installer l'app sur son téléphone

Socialize s'installe sur l'écran d'accueil de votre téléphone comme une application, sans passer par un magasin
d'applications : elle s'ouvre en plein écran, sans barre du navigateur, et peut vous envoyer des
[notifications](#sur-cet-appareil) (sur iPhone et iPad, seulement une fois installée).

### Le menu Installer l'app

Connecté, ouvrez le menu **Installer l'app** (l'icône de téléphone, sous *Réglages*) :

- quand votre navigateur sait installer l'application lui-même (Chrome ou Brave sur Android ; Chrome, Edge ou Brave
  sur ordinateur), un bouton **Installer maintenant** apparaît : touchez-le, puis confirmez dans la fenêtre du
  navigateur ;
- sinon, la page montre la procédure pas à pas, en images. Elle reconnaît votre téléphone et votre navigateur ; vous
  pouvez aussi les choisir : d'abord le **téléphone** (iPhone ou iPad, Android), puis le **navigateur** (Safari,
  Chrome ou Brave).

Sans être connecté, touchez **Installer l'app sur votre téléphone**, sous la carte *Connexion* de l'écran de
connexion : la même aide s'ouvre en plein écran, avec un bouton **Retour à la connexion**.

Dans l'application installée (ouverte depuis son icône), le menu et la carte n'apparaissent plus.

Les procédures sont reprises ci-dessous. Les libellés peuvent varier un peu selon la version du système et du
navigateur.

### iPhone et iPad

Sur iPhone et iPad, l'application s'installe par le menu **Partager** d'iOS, dans Safari ou Chrome (iOS 16.4 ou plus
récent pour Chrome). Brave, Firefox et les autres navigateurs ne proposent pas *Sur l'écran d'accueil* : ouvrez la
page dans Safari.

#### Safari sur iPhone

1. Touchez le bouton **Partager** (un carré et une flèche vers le haut), dans la barre du bas. Sur iOS 26, touchez
   d'abord **⋯** à côté de l'adresse, puis **Partager** ; sur iPad, le bouton est en haut à droite.
2. Faites défiler la liste et touchez **Sur l'écran d'accueil**. Absent ? Touchez **Modifier les actions**, tout en
   bas, pour l'ajouter.
3. Laissez **Ouvrir comme app web** activé (iOS 26), puis touchez **Ajouter**, en haut à droite.
4. Ouvrez Socialize depuis son icône sur l'écran d'accueil.

#### Chrome sur iPhone

1. Touchez le bouton **Partager**, à droite de la barre d'adresse (ou le menu **⋯** en bas, puis **Partager**).
2. Touchez **Sur l'écran d'accueil**. Absent ? Touchez **Modifier les actions**, tout en bas, pour l'ajouter.
3. Laissez **Ouvrir comme app web** activé s'il est proposé, puis touchez **Ajouter**.
4. Ouvrez Socialize depuis son icône sur l'écran d'accueil.

Il faut iOS 16.4 ou plus récent et un Chrome à jour. Si *Sur l'écran d'accueil* reste introuvable, installez
l'application depuis Safari, comme pour [Brave sur iPhone](#brave-sur-iphone).

#### Brave sur iPhone

Brave sur iPhone et iPad ne propose pas *Sur l'écran d'accueil* (iOS réserve cette action aux navigateurs qui l'ont
prévue, comme Safari et Chrome) : l'installation se fait dans Safari.

1. Copiez l'adresse de Socialize (bouton **Copier l'adresse** de la procédure, ou depuis la barre d'adresse).
2. Ouvrez **Safari**, touchez longuement la barre d'adresse, puis **Coller et aller**.
3. Suivez la procédure de [Safari sur iPhone](#safari-sur-iphone) : **Partager › Sur l'écran d'accueil › Ajouter**.
4. Ouvrez Socialize depuis son icône sur l'écran d'accueil.

### Android

Sur Android, Chrome et Brave proposent souvent l'installation directe (bouton **Installer maintenant** du menu
*Installer l'app*). Sinon, passez par le menu du navigateur. Samsung Internet, Firefox et Edge proposent aussi,
dans leur menu, d'ajouter la page à l'écran d'accueil.

#### Chrome sur Android

1. Touchez le menu **⋮**, en haut à droite.
2. Touchez **Ajouter à l'écran d'accueil** (ou **Installer l'appli**, selon la version).
3. Confirmez avec **Installer** (si Chrome propose « Créer un raccourci », choisissez plutôt **Installer**).
4. Ouvrez Socialize depuis son icône, sur l'écran d'accueil ou dans la liste des applications.

#### Brave sur Android

1. Touchez le menu **⋮**, en bas à droite (en haut à droite si votre barre d'adresse est en haut).
2. Touchez **Ajouter à l'écran d'accueil** (ou **Installer l'appli**).
3. Confirmez avec **Installer**.
4. Ouvrez Socialize depuis son icône, sur l'écran d'accueil ou dans la liste des applications.

### Sur ordinateur

Chrome, Edge et Brave installent l'application depuis l'icône d'installation de la barre d'adresse, ou depuis leur
menu › **Installer**. Elle s'ouvre alors dans sa propre fenêtre.

## Compte et réglages

Tout se règle dans *Réglages*, onglet par onglet.

### Profil

*Réglages › Profil* : nom affiché, biographie, photo de profil et image de couverture (bandeau 4:1). Les deux images
se recadrent dans le navigateur (glisser, zoomer) et se repositionnent plus tard sans les renvoyer. La biographie
accepte les mentions et les liens.

Sur votre profil, l'icône de copie, à droite de votre adresse dans le fédivers (`@nom@instance`), la copie ;
**Modifier le profil** ouvre ces réglages (à droite de cette adresse sur tablette et ordinateur, sous les compteurs sur
téléphone). Pour passer vos photos et vidéos en plein écran, sur un téléviseur par exemple, touchez
*Créer › Diaporama* : voir [Diaporama](#diaporama).

### Confidentialité

Deux cases, dans *Réglages › Profil* :

- **Réserver mes listes à mes abonnés** : les autres visiteurs voient seulement le nombre d'abonnés et d'abonnements,
  pas les listes.
- **Valider moi-même les demandes d'abonnement** : chaque nouvel abonné, d'ici ou du fédivers, attend votre accord
  avant de voir vos publications réservées aux abonnés (voir [Demandes d'abonnement](#demandes-dabonnement)).
  Décocher la case accepte les demandes en attente.

### Mot de passe

*Réglages › Mot de passe* : saisissez votre mot de passe actuel, puis le nouveau deux fois (10 caractères au minimum ;
un mot de passe connu pour avoir fuité est refusé). Vos autres appareils et navigateurs sont déconnectés, celui-ci
reste connecté.

Mot de passe oublié : demandez à un administrateur de vous en choisir un nouveau.

### Apparence

*Réglages › Apparence*, propre à chaque personne et valable sur tous ses appareils :

- **Thème** : clair, sombre, violet nuit ou automatique (suit le réglage de l'appareil), avec aperçu immédiat ;
- **Filtre des médias** : désactivé, léger, moyen ou marqué. Il adoucit les couleurs des photos et vidéos dans les
  fils et les grilles ; la page d'une publication, la visionneuse et les stories gardent les couleurs d'origine. Vos
  fichiers ne sont jamais modifiés.
- **Thème de votre profil public** : celui que voient les visiteurs non connectés sur votre profil (`/@vous`, ses
  abonnés et abonnements) ; *Automatique* suit l'appareil du visiteur. Les personnes connectées gardent leur propre
  thème.

### Langue

L'interface existe en **français** et en **anglais**. Par défaut, elle suit la langue de votre navigateur ; pour en
choisir une, touchez **FR** ou **EN** en bas du menu, sur l'écran de connexion ou dans *Réglages › Apparence ›
Langue*. Le choix est enregistré sur votre compte : il vaut sur tous vos appareils, et les e-mails et notifications
vous arrivent dans cette langue.

Les adresses des pages sont en anglais (`/compose`, `/settings`…) ; les anciennes adresses françaises mènent toujours
à la bonne page.

### Autres onglets

- *Groupes* : vos [groupes d'abonnés](#groupes-dabonnés) ;
- *Immich* et *Synology* : vos [photothèques](#photothèques-immich-et-synology) ;
- *Instagram* : la [publication sur Instagram](#publier-aussi-sur-instagram).

## Publier

Le bouton **Créer** propose *Publication*, *Texte* ou *Story* (voir [Stories](#stories)). Il faut le droit *Publication*,
accordé par un administrateur.

### Créer une publication

- Jusqu'à **20 photos et vidéos**, depuis l'appareil ou une photothèque connectée ([Immich ou Synology
  Photos](#photothèques-immich-et-synology)). Les sélections s'ajoutent ; l'ordre se change par glisser-déposer ou avec ◀ ▶ ; la loupe
  ouvre un aperçu en grand ; un média se retire depuis l'aperçu.
- **Texte alternatif** pour chaque média : décrivez l'image pour les personnes qui utilisent un lecteur d'écran.
- **Légende**, avec `#hashtags`, mentions et liens (voir [Mentions, hashtags et liens](#mentions-hashtags-et-liens)).
- **Lieu** facultatif.
- **Avertissement de contenu** facultatif : les médias restent floutés jusqu'à ce qu'on choisisse de les voir.

Les originaux et leurs métadonnées sont conservés ; les copies publiques ne contiennent pas votre position GPS.

### Publier un texte

En haut de *Nouvelle publication*, deux onglets : **Photos et vidéos** et **Texte**. L'onglet Texte publie un texte
seul, sans photo ni vidéo, jusqu'à 2 200 caractères, avec `#hashtags`, mentions et liens. Il met le texte en avant et
masque ce qui ne sert qu'aux médias : musique et publication sur Instagram. Le texte déjà écrit est gardé quand on
change d'onglet.

Quand le texte contient un lien, la publication montre un **aperçu** du premier : site, titre, description et image de
la page. L'image est copiée sur votre instance : les visiteurs ne chargent rien depuis le site du lien.

Une publication texte part dans le fédivers comme un message ordinaire, lisible depuis Mastodon et les autres
réseaux.

### Ajouter une musique

*Ajouter une musique* cherche des morceaux sous licence Creative Commons dans Openverse : pré-écoute, choix du début
de la boucle de 30 secondes. Le morceau se joue quand la publication est à l'écran ; ses crédits (titre, artiste,
licence) s'affichent sous l'auteur. Vos favoris sont proposés en premier.

### Visibilité

| Visibilité | Qui la voit | Envoyée dans le fédivers |
| --- | --- | --- |
| *Public* | Tout le monde, dans les fils publics | Oui |
| *Non répertorié* | Toute personne qui a le lien, absente des fils | Non |
| *Abonnés* | Vos abonnés acceptés | Oui |
| *Groupes* | Les abonnés membres des groupes choisis (voir [Groupes d'abonnés](#groupes-dabonnés)) | Non |
| *Privé* | Vous seul | Non |

### Après l'envoi

Les photos sont converties en WebP et les vidéos en MP4 en tâche de fond. Une publication avec vidéo reste *en
préparation* pendant la conversion, avec sa progression sur votre profil ; elle paraît ensuite d'elle-même.

### Modifier, archiver ou supprimer

Depuis le menu **⋯** d'une publication :

- **Modifier** : légende, lieu, visibilité, avertissement, médias et diaporamas où elle figure (voir
  [Depuis une publication](#depuis-une-publication)) ;
- **Archiver** : la publication quitte le profil et les fils mais reste visible pour vous dans *Archives* ; elle
  revient en la désarchivant ;
- **Supprimer** : définitivement, ici et dans le fédivers.

### Partager par lien

Pour montrer une publication à quelqu'un qui n'a pas de compte, ouvrez son menu **⋯** puis **Partager par lien…**.
Choisissez la durée du lien (*1 jour*, *7 jours*, *30 jours* ou *90 jours*), puis touchez **Créer le lien** ; touchez
**Copier** et envoyez le lien comme vous voulez (message, e-mail…). Dans WhatsApp, iMessage, Telegram, Messenger et
la plupart des messageries, le lien s'affiche avec un **aperçu** : la première photo (ou l'image de la première vidéo),
« Publication de » suivi de votre nom, et le début de la légende. Cet aperçu reste dans la conversation, même après
l'expiration du lien ; la fabrication de l'aperçu ne compte pas comme une visite.

- **Ce que voit la personne** : sans se connecter, la publication en lecture seule (photos et vidéos, légende, date,
  votre nom), même si elle est réservée à vos abonnés, à un groupe ou privée. Elle peut **télécharger** chaque photo
  ou vidéo dans son fichier d'origine. Ni j'aime ni commentaires.
- **Voir dans Socialize** : ce bouton ouvre la publication dans l'application. Une personne sans compte, ou pas
  encore connectée, passe d'abord par l'écran de connexion (où elle peut aussi créer un compte, si les inscriptions
  sont ouvertes) ; dans l'application, la visibilité habituelle de la publication s'applique. Un compte connecté qui ne
  peut pas la voir n'a pas ce bouton.
- **Liens actifs** : la même page liste les liens encore valables, avec leur date d'expiration et leur nombre de
  visites (les vôtres ne comptent pas). **Révoquer** ferme un lien aussitôt.
- **Fin du lien** : après sa date d'expiration, ou si vous archivez ou supprimez la publication, le lien ne s'ouvre
  plus. Les liens expirés sont effacés chaque jour.

Les photos et vidéos affichées ont leur propre adresse, longue et impossible à deviner : une personne qui l'aurait
copiée pendant la validité du lien pourrait encore les ouvrir ensuite. Le téléchargement des originaux, lui, s'arrête
avec le lien.

## Stories

Une story est une photo ou une vidéo visible **24 heures**.

### Publier une story

*Créer › Story* : jusqu'à 10 photos ou vidéos à la fois, chacune devenant une story. Des textes et une musique sont
facultatifs. La visibilité se choisit comme pour une publication : tout le monde, vos abonnés ou des
[groupes](#groupes-dabonnés).

#### Décorer une story en plein écran

Sous les médias choisis, touchez une story (ou *Textes, stickers, filtres et musique*) : elle s'ouvre en plein écran,
comme sur Instagram, avec ses outils par-dessus. Chaque story a ses propres textes (10 au plus), stickers (10 au plus)
et filtre ; les vignettes du bas passent d'une story à l'autre. *Terminé*, la flèche ou le bouton Retour du téléphone
ramènent au formulaire, sans rien perdre.

- **Texte** : *Aa*, ou touchez la story à l'endroit voulu, et écrivez **directement sur la story** (sur plusieurs
  lignes si besoin). Au-dessus du clavier, la **couleur** et la **police** (*Classique*, *Élégante*, *Machine à
  écrire*, *Manuscrite*, *Affiche*, *Néon*) ; en haut, le bouton *A* change le **fond** (aucun, plein, translucide,
  contour) et le suivant l'**alignement** ; le curseur vertical à gauche règle la **taille**. *Terminé* pose le texte ;
  touchez-le pour le reprendre.
- **Placer** : faites glisser un texte ou un sticker ; pincez-le à deux doigts pour l'agrandir ou le faire pivoter
  (sur ordinateur : la molette, ou les curseurs de taille et de rotation). **Retirer** : faites-le glisser sur la
  corbeille, ou touchez la corbeille du bas une fois le sticker choisi.
- Au clavier : Tab va d'un calque à l'autre, Entrée reprend un texte, les flèches déplacent, Suppr retire, Échap
  termine puis ferme.

Les textes et stickers s'affichent à la même place dans la visionneuse, quel que soit l'écran.

#### Stickers

*☺* ouvre un panneau à trois onglets :

- **Emojis** : un emoji fréquent, ou n'importe lequel tapé dans *Autre emoji*.
- **Infos** : une **mention** (@compte, lien vers son profil dans la visionneuse), un **hashtag**, un **lieu** ou
  l'**heure**.
- **Images et GIF** : des images libres d'**OpenMoji** (emojis dessinés), d'**Openverse** (*Images* : illustrations
  détourées ; *GIF animés*). La recherche se fait en anglais (*heart*, *sun*, *cat*…). L'image choisie est copiée sur
  le serveur à la publication ; son auteur et sa licence s'affichent en haut de la story.

#### Filtres

*✨* affiche le bandeau des **filtres** (*Original*, *Lumineux*, *Chaud*, *Froid*, *Vintage*, *Noir et blanc*,
*Intense*, *Pastel*) ; on peut aussi **balayer** la story vers la gauche ou la droite : le nom du filtre s'affiche.

#### Musique et son des vidéos

*♫* ouvre la **musique**, commune à toutes les stories publiées ensemble. Avec une musique, *Son des vidéos sous la
musique* règle le son d'origine d'une
story vidéo : **Coupé** (la musique seule), **En fond** ou **Plein**. Pour partager la story sur Instagram, textes et musique sont incrustés dans le
fichier (voir [Instagram](#instagram)).

### Regarder les stories

La barre des stories, en haut du fil, montre d'abord les vôtres, puis les stories non vues des comptes suivis. Un
appui à droite passe à la suivante, à gauche revient en arrière ; un appui long met en pause.

Vous voyez qui a vu vos stories.

### Mettre une story à la une

Une story expirée rejoint vos archives de stories. Depuis *Mes stories*, mettez-la **à la une** : elle reste alors sur
votre profil, sous la photo de profil, regroupée avec d'autres sous un titre de votre choix.

- **Plusieurs à la fois** : cochez les stories voulues (en cours ou archivées), choisissez une story à la une existante
  ou *Nouvelle story à la une…* avec son titre, puis **Mettre à la une**.
- **Retirer une story** : bouton *Retirer de la une* sous sa vignette, ou depuis la page *Modifier* de la story à la
  une. La story reste dans vos archives ; une story à la une vidée de toutes ses stories disparaît.
- **Modifier** une story à la une : changez son titre et son **image de couverture**, une photo de l'appareil ou de
  votre photothèque Immich ou Synology Photos (recadrée en rond). Sans image choisie, la couverture est la story la plus
  récente ; cochez *Revenir à la couverture automatique* pour y revenir.

## Diaporama

Le diaporama passe vos photos et vos vidéos en plein écran, en fondus enchaînés, avec leurs légendes et une musique.
Il est fait pour être projeté sur un téléviseur depuis votre téléphone. Il est fait de vos propres publications ; une
fois enregistré, il se relance tel quel et se partage avec d'autres comptes, d'ici ou du fédivers.

### Régler le diaporama

Touchez **Créer**, puis **Diaporama**. L'écran de réglage propose :

- **Du / Au** : la période des publications retenues (facultative) ;
- **Visibilité** : les publications publiques, non répertoriées, réservées aux abonnés, à des groupes ou privées ;
  décochez celles à écarter (par exemple, ne garder que les publiques avant de projeter devant du monde). Chacun de
  vos groupes a sa case (*Groupe : Amis*, *Groupe : Famille*…) : une publication réservée à plusieurs groupes est
  gardée si l'un d'eux est coché ;
- **Médias** : photos et vidéos, photos seules ou vidéos seules ;
- **Cadrage** : *Photo entière* (sans recadrage, sur un fond flou fait de la même image) ou *Remplir l'écran*
  (photos et vidéos recadrées pour couvrir tout l'écran, sans bandes) ;
- **Ordre** : du plus ancien au plus récent, l'inverse, ou au hasard ;
- **Durée d'une photo**, de 3 à 20 secondes ;
- **Tous les médias de chaque publication**, ou seulement le premier ;
- **Légendes et descriptions** : la légende de la publication, la description de la photo, la date et le lieu ;
- **Musique ajoutée aux publications** : jouée pendant leurs photos ;
- **En boucle** : le diaporama recommence à la fin.

Sous les réglages, toutes vos publications avec photo ou vidéo sont cochées : décochez celles à laisser de côté
(*Tout cocher* et *Tout décocher* agissent sur celles de la période, des visibilités et du type choisis). Le nombre de médias retenus
et la durée approximative s'affichent dans la carte **Visualiser**, au-dessus du bouton **Lancer le diaporama** (et de
*Vidéo pour le téléviseur*).

La grille propose au plus les 500 publications les plus récentes de la période choisie : changer les dates **Du** et
**Au** la recharge (les publications décochées le restent). Pour retrouver des publications plus anciennes, choisissez
une période qui les contient.

Chaque vignette montre la date de la publication en bas à gauche, et sa **portée** en bas à droite (*Public*,
*Abonnés*, *Privé*, ou le nom de ses groupes). Une publication de plusieurs photos ou vidéos se parcourt avec les
flèches de la vignette, ou d'un glissement du doigt vers la gauche ou la droite ; le compteur (*1/3*) indique le média
affiché.

Pour choisir la **couverture** du diaporama (l'image de sa vignette dans l'écran *Diaporamas*), affichez la photo
voulue dans sa vignette, puis touchez le bouton rond à côté de la case : la vignette est entourée et marquée
*Couverture*. Le toucher de nouveau revient au choix automatique, la première publication retenue (c'est aussi le
cas si la publication de la couverture est décochée).

### Musique de fond

Choisissez une musique libre comme pour une publication (recherche, écoute, favoris). Elle démarre en fondu et joue
pendant les photos et les vidéos sans son, sans s'interrompre. Pendant une vidéo qui a son propre son, elle continue mais baisse en fondu,
pour laisser entendre la vidéo, puis reprend son volume à la photo ou à la vidéo sans son qui suit ; pendant les photos d'une publication qui a sa propre musique, celle-ci prend le relais, en fondu elle aussi.
Le bouton de son coupe ou rétablit le tout.

### Pendant le diaporama

L'écran de lancement montre le titre du diaporama sur la grille de ses photos et vidéos, assombrie, avec les boutons
**Lancer** et **Projeter** (qui déplie les conseils de la section
[Projeter sur un téléviseur](#projeter-sur-un-téléviseur)), et dessous, pour un diaporama enregistré,
**Voir les publications** (voir [Diaporamas enregistrés](#diaporamas-enregistrés)), puis, pour vos propres diaporamas,
**Modifier les réglages**.

Touchez **Lancer** : le diaporama s'ouvre par un fondu depuis le noir, et se termine par un fondu vers le noir. Les
photos bougent lentement (effet Ken Burns) ; si votre appareil demande de réduire les animations, elles restent
fixes. La diapositive suivante est chargée à l'avance, vidéos comprises, pour que rien ne s'arrête.

- **Commandes** : touchez l'écran (ou bougez la souris) pour les afficher ; elles disparaissent après quelques
  secondes. Précédente, pause, suivante, miniatures, cadrage (photo entière ou écran rempli, à changer à tout moment),
  son, plein écran et quitter.
- **Miniatures** : le bouton à droite de « Suivante » affiche toutes les photos et vidéos du diaporama, celle en cours
  mise en valeur. Le diaporama s'arrête le temps de choisir : touchez une miniature pour le reprendre à partir d'elle,
  ou touchez ailleurs pour le reprendre là où il en était.
- **Gestes** : balayez vers la gauche ou la droite pour passer d'une diapositive à l'autre.
- **Clavier** : flèches, espace (pause), M (son), R (cadrage), F (plein écran), G (miniatures), Échap (quitter).

L'écran du téléphone reste allumé pendant le diaporama. À la fin, choisissez *Revoir*, *Modifier les réglages* ou
*Retour aux diaporamas* (*Retour au profil* tant que vous n'en avez aucun). En quittant le diaporama (croix ou Échap), vous revenez à l'écran de réglage tel que vous l'aviez
laissé : période, visibilités, médias, publications cochées et musique sont gardés pour le lancer de nouveau.

### Diaporamas enregistrés

Pour garder un diaporama, donnez-lui un **titre** dans la carte **Enregistrer** (chacun de vos diaporamas a le sien), puis touchez **Enregistrer le diaporama** :
tous ses réglages sont gardés (période, visibilités, médias, ordre, publications cochées, musique…). Pour le partager
tout de suite, indiquez dans **Partager avec** un ou plusieurs comptes (`@nom` ou `@nom@serveur`, séparés par des
espaces) : ils le reçoivent dès l'enregistrement (voir [Partager un diaporama](#partager-un-diaporama)). Un compte
introuvable, et le diaporama n'est pas enregistré : corrigez la liste, puis enregistrez de nouveau. En le modifiant,
les comptes avec qui il est déjà partagé sont rappelés sous ce champ. L'entrée
**Diaporamas** apparaît alors dans le menu, sous *Créer* ; elle n'est visible que si vous avez enregistré un diaporama,
ou si quelqu'un vous en a partagé un.

L'écran *Diaporamas* a deux onglets ; ils ne s'affichent que si les deux ont du contenu (sinon, l'écran montre
directement le seul qui en a). Les diaporamas y sont présentés en
vignettes, trois par ligne : la première photo du diaporama en fond, assombrie, son titre, et en bas des boutons ronds
(leur nom s'affiche au survol). Toucher la vignette lance le diaporama ; sur téléphone, c'est la seule façon de le
lancer, et seuls le titre et les boutons sont affichés.

- **Mes diaporamas** : vos diaporamas enregistrés, chacun avec les comptes avec qui il est partagé. *Lire* les lance tels quels ; *Modifier* rouvre leur écran de
  réglage (touchez de nouveau *Enregistrer le diaporama* pour garder les changements) ; *Partager* choisit qui peut
  les regarder. Pour effacer un diaporama, ouvrez-le avec *Modifier* : *Supprimer*, en bas de l'écran, l'efface après
  confirmation.
- **Partagés avec moi** : les diaporamas que d'autres comptes vous ont partagés, avec le nom de la personne. *Lire* les
  lance ; leurs réglages ne se modifient pas. *Retirer de ma liste*, après confirmation, met fin au partage : vous n'y
  avez plus accès, sauf si la personne vous le partage de nouveau.

Le bouton **Voir les publications** (sur chaque vignette, et sur l'écran de lancement d'un diaporama enregistré)
montre les publications du diaporama en liste, comme dans le fil : photos et vidéos, légende, j'aime et commentaires,
de la plus récente à la plus ancienne, quel que soit l'ordre du diaporama. Les suivantes se
chargent en faisant défiler la page. En haut, **Lancer le diaporama** le reprend dans le lecteur, et pour vos propres
diaporamas, **Modifier les réglages** rouvre leur écran de réglage. Dans un diaporama qu'on vous a partagé, une
publication que vous ne pourriez pas voir ailleurs (réservée aux abonnés, à un groupe, ou privée) s'affiche sans
j'aime, commentaires ni lien vers sa page.

### Depuis une publication

Quand vous avez des diaporamas enregistrés, les écrans de création et de modification d'une publication avec photos
ou vidéos montrent la rubrique **Diaporamas** : cochez ceux où la publication doit figurer, décochez pour l'en
retirer. Les diaporamas sont mis à jour à l'envoi du formulaire.

Une publication plus ancienne ou plus récente que la période d'un diaporama élargit cette période jusqu'à son jour
(les autres publications n'y entrent pas : seules celles cochées y figurent). Si le diaporama ne montre que les photos,
que les vidéos ou certaines visibilités, une publication qui ne leur correspond pas y est gardée sans y paraître : un
message le signale, comme pour un diaporama déjà plein (500 publications).

### Partager un diaporama

Dans *Diaporamas › Mes diaporamas*, touchez **Partager**, puis indiquez le compte : `@nom` pour un compte de cette
instance, `@nom@serveur` pour un compte du fédivers (Mastodon, Pixelfed…). Dès le « @ », des comptes
sont proposés comme pour une [mention](#mentions-hashtags-et-liens) : ceux que vous suivez, puis ceux qui correspondent à la
saisie.

Partager vaut autorisation : la personne voit **toutes** les photos et vidéos du diaporama, même celles réservées à vos
abonnés, à un groupe ou privées.

- Un compte de cette instance reçoit une notification, dans l'application et sur ses appareils s'il les a activés
  (*Notifications › Sur cet appareil*), et retrouve le diaporama dans *Diaporamas › Partagés avec moi*.
- Un compte du fédivers reçoit un **message privé** avec un lien qui ouvre le diaporama sans se connecter. Ce lien lui
  est propre : ne le transférez pas.

Pour partager **plusieurs diaporamas d'un coup**, cochez-les dans *Mes diaporamas* (rond en haut à gauche de chaque vignette) : la carte **Partager la sélection**
apparaît sous la liste dès le premier diaporama coché. Indiquez-y les comptes, puis touchez *Partager la sélection*. Chaque diaporama coché est
partagé avec chaque compte ; ceux qui y avaient déjà accès ne sont pas prévenus une seconde fois.

Dans tous ces champs, vous pouvez indiquer plusieurs comptes, séparés par des espaces (`@lea @tom@mastodon.social`). Si
l'un d'eux est introuvable, rien n'est partagé : corrigez la liste et recommencez.

*Retirer* met fin au partage : la personne n'y a plus accès, et le message privé envoyé dans le fédivers est supprimé.
Supprimer le diaporama retire tous ses partages ; vos publications ne sont pas touchées.

### Projeter sur un téléviseur

Le diaporama s'affiche sur le téléviseur par recopie de l'écran du téléphone :

- **iPhone et iPad** : ouvrez le centre de contrôle, touchez *Recopie de l'écran* et choisissez l'Apple TV ou le
  téléviseur compatible AirPlay ; ou branchez un adaptateur HDMI. Tournez le téléphone en paysage. Safari ne permet
  pas le plein écran sur iPhone : lancez le diaporama depuis [l'app installée](#installer-lapp-sur-son-téléphone) pour que ses barres
  disparaissent.
- **Android** : dans les réglages rapides, touchez *Caster l'écran* (ou *Smart View* selon les modèles) ; ou branchez un
  câble USB-C vers HDMI.
- **Ordinateur** : branchez le téléviseur en HDMI, puis passez en plein écran (bouton ou touche F).

### Vidéo pour le téléviseur

Le bouton **Vidéo pour le téléviseur (AirPlay, HDMI)**, sous les réglages, fabrique sur le serveur une vidéo du
diaporama, avec les mêmes réglages : durée des photos, cadrage (photo entière ou écran rempli), légendes des
publications (texte, date et lieu) et musique de fond. Le son des vidéos n'y est pas repris. La vidéo occupe tout le
téléviseur, sans bandes noires ; la lecture peut commencer quelques secondes après le lancement, pendant que la suite
se fabrique. Elle est supprimée au bout de quelques heures.

Choisissez ensuite comment le téléviseur est relié :

- **AirPlay** (Apple TV, téléviseur compatible ou application de réception) : touchez *Choisir le téléviseur* et
  sélectionnez-le (pas la recopie de l'écran), puis lancez la lecture. Le téléviseur lit la vidéo lui-même : le
  téléphone la met en pause et la reprend, et le carrousel des photos et vidéos la fait repartir de celle que vous
  touchez (le téléviseur la recharge en quelques secondes).
- **Adaptateur HDMI** : branchez l'adaptateur, puis touchez *Plein écran*. Le téléphone lit la vidéo : ses commandes
  servent à la lecture, le carrousel (ou, en plein écran, les boutons piste suivante et précédente du centre de
  contrôle) passe d'une photo à l'autre.

On passe d'un mode à l'autre sans refaire la vidéo, à la photo en cours. Pour quitter AirPlay, choisissez « iPhone »
dans la liste qui s'ouvre (ou coupez AirPlay depuis le centre de contrôle).

## Groupes d'abonnés

Les groupes réservent des publications et des stories à une partie de vos abonnés : famille, amis proches…

### Créer un groupe

*Réglages › Groupes* : créez un groupe, nommez-le et choisissez ses membres parmi vos abonnés. Un même abonné peut être
dans plusieurs groupes, et les comptes Mastodon connectés ici peuvent en faire partie.

### Publier pour un groupe

À la publication, choisissez la visibilité *Groupes* et un ou plusieurs groupes. Les membres voient un badge *Groupe*
sur la publication ; vous seul voyez les noms des groupes.

Les publications réservées à des groupes restent sur l'instance : elles ne partent jamais dans le fédivers.

Supprimer un groupe rend privées les publications qui ne visaient que lui.

## Fil et interactions

### Les fils

- **Publications** (accueil) : vos publications et celles des comptes que vous suivez, des plus récentes aux plus
  anciennes, réparties en trois onglets :
  - **Abonnements** : tous les comptes suivis ;
  - **Instance** (onglet affiché par défaut) : les comptes de cette instance que vous suivez, et vos propres
    publications ;
  - **Fédéré** : les comptes du fédivers que vous suivez (Mastodon, Pixelfed…) ;
- **Local** (menu) : toutes les publications publiques des comptes de cette instance, suivis ou non, pour en
  découvrir de nouveaux.

### Publications texte

Les publications sans photo ni vidéo, d'ici ou du fédivers, s'affichent dans le fil comme les autres : le texte à la
place des médias, coupé après six lignes (*Afficher plus* le déplie), avec l'aperçu de leur premier lien. Avec un
avertissement de contenu, le texte attend qu'on choisisse de l'afficher.

Sur un profil, deux onglets : **Photos**, la grille des publications avec médias, et **Textes**, la liste des
publications texte, chacun avec son nombre. Le profil s'ouvre sur celui qui en a le plus.

Le profil d'un compte du fédivers montre ses publications récentes, même si personne ne le suit encore ici, et les
nombres d'abonnés, d'abonnements et de publications donnés par son instance.

### J'aime et commentaires

- **J'aime** avec le cœur ou un double appui sur le média ; le compteur montre qui a aimé.
- **Commentaires** directement dans le fil ou sur la page de la publication. L'auteur d'un commentaire, comme celui de
  la publication, peut le supprimer.

### Le menu d'une publication

Le menu **⋯** permet d'ouvrir la publication, de la partager (lien, e-mail, Facebook, Instagram, partage du système),
de la voir sur son instance d'origine, et pour vos publications de la partager par lien avec expiration (voir
[Partager par lien](#partager-par-lien)), de l'épingler sur votre profil, de la modifier, l'archiver ou la
supprimer.

### Épingler sur le profil

*⋯ › Épingler sur le profil* place une de vos publications en tête de votre profil, avant les plus récentes, marquée
d'une punaise ; trois au plus, la dernière épinglée devant les autres. Une publication texte s'épingle en tête de
l'onglet *Textes*. L'épinglage ne change pas sa visibilité : une publication réservée aux abonnés reste invisible des
autres. *⋯ › Désépingler du profil* lui rend sa place ; l'archiver la désépingle aussi.

### Photos et vidéos

Les vidéos se lisent sans le son quand elles sont à l'écran ; le bouton du son vaut pour toutes. Si l'appareil bloque la lecture automatique (mode économie d'énergie sur iPhone et iPad), un bouton ▶ apparaît sur la vidéo : touchez-le pour la lancer. Un clic sur une photo
ou une vidéo ouvre la visionneuse plein écran : flèches, clavier ou balayage pour passer d'un média à l'autre.

Pour zoomer, pincez une photo ou une vidéo avec deux doigts : dans le fil, le média grossit sous vos doigts et reprend
sa place quand vous les levez. Dans la visionneuse, le zoom reste : pincez, touchez deux fois (ou double-cliquez)
l'endroit à agrandir, ou pincez le pavé tactile ; déplacez ensuite le média au doigt ou à la souris. Touchez de
nouveau deux fois, ou touchez à côté du média, pour revenir à la taille normale.

## Mentions, hashtags et liens

Dans les légendes, les commentaires et la biographie :

| Saisie | Devient |
| --- | --- |
| `@nom` | une mention d'un compte de cette instance |
| `@nom@instance` | une mention d'un compte du fédivers (Mastodon, Pixelfed…) |
| `ig:@nom` | un lien vers un compte Instagram |
| `#mot` | un hashtag |
| `https://…`, `www.exemple.fr`, `exemple.fr/page` | un lien |

### Mentionner un compte

Dans une légende ou un commentaire, les suggestions apparaissent dès « @ » : comptes suivis, comptes d'ici, puis du
fédivers. Un second « @ » bascule vers les comptes du fédivers seulement, et une adresse complète encore inconnue est cherchée sur son serveur. Échap ferme
les suggestions, Ctrl+Espace les rouvre. Les comptes mentionnés sont prévenus, ici comme dans le fédivers.

### Les liens

Les adresses web deviennent des liens, sur la page comme dans le fédivers, avec ou sans `https://`. Elles s'affichent
raccourcies : `https://www.exemple.fr/une/page/longue` devient `exemple.fr/une/page/lon…`. La ponctuation qui suit une
adresse n'en fait pas partie.

Un `#` ou un `@` à l'intérieur d'une adresse n'est ni un hashtag ni une mention.

## Suivre et être suivi

### Trouver des comptes

*Rechercher* trouve les comptes par nom, ou par adresse du fédivers (`@nom@instance`). Suivre un compte distant
importe ses publications photo et vidéo récentes.

### Suivre un compte

*Suivre* sur son profil. Si le compte valide ses abonnés, le bouton affiche *Demande envoyée* jusqu'à son accord ; la
demande s'annule d'un clic. Ses publications réservées aux abonnés ne vous sont visibles qu'une fois la demande
acceptée.

### Demandes d'abonnement

Avec le réglage *Valider moi-même les demandes d'abonnement* (voir [Confidentialité](#confidentialité)),
chaque demande vous est notifiée. La page *Demandes*, ouverte depuis le compteur de votre profil ou la notification,
liste les comptes en attente avec **Accepter** et **Refuser**. Un compte refusé n'est pas prévenu explicitement ; il
peut redemander plus tard.

### Gérer vos abonnés et abonnements

Sur votre profil, les compteurs *abonnés* et *abonnements* ouvrent les listes : **Retirer** un abonné (il n'est pas
prévenu) ou **Ne plus suivre** un compte.

## Notifications

### Dans l'application

*Notifications* liste ce qui vous concerne, d'ici et du fédivers : « J'aime », commentaires, mentions, demandes
d'abonnement et [diaporamas partagés](#partager-un-diaporama). Une notification ouvre la publication, le
diaporama ou la page concernée et se marque lue ; elle peut aussi être
marquée non lue ou supprimée, une à une ou toutes ensemble.

Les administrateurs sont aussi prévenus des nouveaux comptes : la notification mène à l’administration, pour accorder
ses droits au compte, ou au profil d’un compte Mastodon qui se connecte pour la première fois.

### Sur cet appareil

*Notifications › Sur cet appareil* active les notifications du téléphone ou de l'ordinateur (sur iPhone et iPad, après
avoir [installé l'application](#installer-lapplication)). Chaque type peut être coupé :

- nouvelles publications et nouvelles stories des comptes suivis ;
- « J'aime » et commentaires sur vos publications ;
- mentions de votre compte, dans une publication ou un commentaire ;
- demandes d'abonnement à valider ;
- diaporamas partagés avec vous.

Le réglage vaut pour chaque appareil activé ; *Désactiver* l'arrête sur celui-ci.

Connecté avec un compte Mastodon, vous recevez aussi ces notifications sur l'appareil : celles qui naissent ici (les
comptes d'ici que vous suivez, leurs « J'aime », commentaires et mentions…), tant que vous restez connecté. Celles de
votre serveur Mastodon restent envoyées par votre application Mastodon.

Dans Brave sur ordinateur, l'activation échoue tant que *Utiliser les services Google pour la messagerie push* est
désactivé : activez-le dans `brave://settings/privacy`, redémarrez Brave, puis réessayez.

## Photothèques Immich et Synology

Une photothèque connectée permet de choisir les médias d'une publication directement dans vos albums. Les originaux
sont copiés avec leurs métadonnées (date, lieu, appareil) au moment de publier.

### Immich

*Réglages › Immich* : adresse du serveur Immich et clé API, créée dans Immich (*Paramètres du compte › Clés API*) avec
les droits `user.read`, `asset.read`, `asset.view`, `asset.download`, `asset.statistics`, `album.read`,
`album.create` et `albumAsset.create`. La clé est chiffrée et jamais réaffichée.

À la création d'une publication, l'onglet **Immich** montre la photothèque par jour et par lieu, avec un filtre par
album et *Aller au* pour sauter à une date. Un clic sélectionne une vignette, la loupe ouvre l'aperçu en grand. Les
médias publiés peuvent rejoindre un album Immich *Publié sur Socialize*. Les photos live sont prises en charge.

### Synology Photos

*Réglages › Synology* : adresse du serveur Synology (DSM 7), identifiant et mot de passe DSM, et code à usage unique si
la double authentification est active. Seule la session ouverte est gardée, chiffrée, jamais le mot de passe.

L'onglet **Synology Photos** propose l'espace personnel, l'espace partagé et les albums, avec les mêmes aperçus et
sélections qu'Immich. Quand la session expire, Socialize propose de se reconnecter.

### Mélanger les sources

Médias de l'appareil, d'Immich et de Synology Photos se mêlent dans une même publication ; la légende et le lieu sont
préremplis depuis la photothèque quand ils y figurent. Les mêmes onglets servent à choisir l'image de couverture d'une
[story à la une](#mettre-une-story-à-la-une).

## Instagram

### Publier aussi sur Instagram

*Réglages › Instagram* connecte un compte Instagram **professionnel** (Créateur ou Entreprise, exigé par Instagram).
Des règles choisissent les visibilités pour lesquelles *Publier aussi sur Instagram* est coché d'avance, et si elles
valent pour les stories ; la case reste modifiable à chaque publication.

L'envoi se fait en tâche de fond quand les médias sont prêts. Son état s'affiche sur la publication, avec *Réessayer*
en cas d'échec. La connexion demande une application Meta, que l'administrateur de l'instance peut fournir.

Une publication déjà en ligne, jamais envoyée, part après coup avec **Publier sur Instagram** du menu **⋯** (fil,
profil ou page de la publication), ou en cochant *Publier aussi sur Instagram* dans *Modifier*. Si une vidéo vient
d'être ajoutée, l'envoi attend qu'elle soit prête. Les publications texte ne partent pas : Instagram n'accepte que des
photos et des vidéos.

### Partager vers Instagram

Sans compte professionnel, **Partager vers Instagram** (menu **⋯** d'une publication, ou *Mes stories*) ouvre le
partage du téléphone avec les photos et les vidéos, et copie la légende : il reste à la coller dans Instagram. Sur
ordinateur, les fichiers se téléchargent.

Une story avec des textes, des stickers, un filtre ou une musique part **telle que vous la voyez** : textes,
stickers (GIF animés compris) et filtre incrustés, musique intégrée au son (une photo avec musique devient une vidéo de 15 secondes ; une vidéo est coupée à 60 secondes, la limite
d'Instagram). Il en va de même pour *Publier aussi sur Instagram*.

### Mentionner un compte Instagram

`ig:@nom` dans une légende devient un lien vers ce compte Instagram, et une vraie mention dans la copie envoyée sur
Instagram (voir [Mentions, hashtags et liens](#mentions-hashtags-et-liens)).

## Importer son archive Instagram

Avec le droit *Import Instagram*, accordé par un administrateur, vous rapatriez tout votre historique Instagram
(*Réglages › Instagram › Importer mon archive*) : publications, carrousels, vidéos, publications archivées et stories,
avec leurs dates d'origine. Un import en cours y est signalé, avec un bouton pour le reprendre.

### Demander l'archive à Instagram

Dans Instagram : *Espace Comptes › Vos informations et autorisations › Télécharger vos informations*. Choisissez le
format **JSON**, depuis le début, et au moins le *Contenu* (publications, stories). Instagram envoie un ou plusieurs
fichiers `.zip`.

### Envoyer l'archive

Envoyez les fichiers `.zip` (jusqu'à 20 Go en tout). L'envoi part par morceaux et **reprend** après une coupure. Les
messages privés ne sont jamais lus.

### Choisir ce qui est importé

Une fois l'archive analysée, choisissez la visibilité de l'import, puis, publication par publication, une autre
visibilité, *Archiver* ou *Ne pas importer*. Un groupe d'abonnés par défaut est facultatif.

### Après l'import

Les publications gardent leur date, les carrousels leur ordre ; les publications archivées sur Instagram rejoignent
vos archives et les stories vos archives de stories. Relancer un import ne crée aucun doublon.

Les publications publiques importées ne sont pas annoncées à vos abonnés du fédivers, pour ne pas les inonder. Dans les
légendes importées, `@nom` mène au profil Instagram de ce compte.

## Avec un compte Mastodon

Si l'instance le permet, une personne qui a déjà un compte Mastodon utilise Socialize **sans créer de compte
ici**, depuis l'onglet *Mastodon* de l'écran de connexion.

### Se connecter avec Mastodon

1. Choisissez votre **serveur** (par exemple mastodon.social) et indiquez votre **identifiant**, sans le @ : `alice`
   pour `@alice@mastodon.social`. Une adresse complète `@alice@serveur` fonctionne aussi.
2. *Continuer sur Mastodon* ouvre la page de votre serveur : vous y tapez votre mot de passe, puis vous autorisez
   Socialize.
3. De retour ici, vous êtes connecté.

Les liens sous le formulaire mènent au serveur choisi : *Créer un compte Mastodon* et *Mot de passe Mastodon
oublié ?*.

### Ce qui change avec un compte Mastodon

- **Profil** : ce sont vos publications Mastodon ; le profil se modifie sur votre serveur Mastodon.
- **Fil** : les publications des comptes que vous suivez et que l'instance connaît, comptes d'ici compris.
- **Stories** : celles des comptes d'ici que vous suivez.
- **« J'aime », commentaires et abonnements** passent par votre serveur Mastodon.
- **Abonnés** : si votre compte Mastodon valide lui-même ses abonnés, les demandes venues d'ici s'acceptent ou se
  refusent dans *Demandes*, et un abonné se retire depuis la liste de vos abonnés ; votre serveur Mastodon s'en charge.
- **Notifications** : « J'aime », commentaires, mentions et demandes d'abonnement venus d'ici apparaissent dans
  *Notifications*, comme pour un compte d'ici ; votre application Mastodon vous prévient aussi. Dans l'application
  installée sur l'écran d'accueil, *Notifications › Sur cet appareil* les envoie aussi sur le téléphone, avec les
  nouvelles publications et stories des comptes d'ici que vous suivez ([détails](#sur-cet-appareil)).
- **Apparence** : thème et filtre des médias se choisissent ici, dans *Apparence* (menu) ; les autres réglages
  restent sur votre serveur Mastodon.
- **Publier** : les photos, vidéos et textes publiés depuis Socialize partent sur votre compte Mastodon ; l'onglet
  *Texte* publie un message sans média.
- **Import Instagram** : possible si un administrateur l'autorise, depuis *Apparence › Instagram* ; l'archive est
  publiée sur votre compte Mastodon.

Socialize agit avec l'autorisation accordée à la connexion, sans jamais connaître votre mot de passe Mastodon.

### Créer un compte Mastodon

Si l'administrateur l'a prévu, l'écran de connexion propose aussi de créer un compte sur un serveur Mastodon choisi.

## Administration

Le premier compte créé sur une instance est administrateur. Les administrateurs trouvent **Administration** dans le
menu.

### Comptes

*Administration › Comptes* liste les comptes de l'instance, administrateurs signalés, et les comptes Mastodon
connectés.

- **Créer un compte** : e-mail, nom d'utilisateur, nom affiché, mot de passe (sans longueur minimale ici) et droits.
- **Droits**, accordés ou retirés compte par compte :

| Droit | Permet |
| --- | --- |
| *Publication* | Publier, créer des stories, publier depuis Immich et Synology Photos |
| *Import Instagram* | Importer une archive Instagram (avec *Publication*) |

Un nouveau compte n'a aucun droit tant qu'un administrateur ne l'accorde pas ; un administrateur a les deux. Vous êtes
prévenu de chaque nouveau compte dans les notifications.

- **Mot de passe** : en choisir un nouveau pour un compte qui l'a oublié, puis le lui transmettre ; ses appareils sont
  déconnectés.
- **Photo et couverture** d'un compte, à remplacer si besoin.
- **Supprimer** un compte, ou retirer l'accès d'un compte Mastodon connecté.
- **Date d'une publication** : modifiable depuis la publication elle-même.

### Invitations

*Administration › Invitations* crée un lien d'inscription à usage unique, valable 7 jours, envoyé par e-mail ou copié
pour le transmettre autrement. Il fonctionne même quand les inscriptions sont fermées ; une invitation en attente peut
être révoquée.

**Supprimer**, après confirmation, retire une invitation de la liste, quel que soit son état. Une invitation en attente
supprimée ne fonctionne plus ; le compte créé avec une invitation utilisée n'est pas touché.

### Bloc Instance

*Administration › Instance* modifie le bloc affiché à côté des fils : un titre et un texte en Markdown, avec une barre
d'édition (gras, liens, listes, images). Il convient à un mot d'accueil, aux règles de l'instance ou à un contact.

### Réglages du serveur

Ces choix se font dans la configuration de l'instance (fichier d'environnement), puis au redémarrage :

- `REGISTRATION` : `invite` (sur invitation, par défaut), `open` ou `closed` ;
- `HOME_LOGIN_ONLY=1` : tout cacher aux visiteurs non connectés ;
- `MASTODON_LOGIN` : connexion avec Mastodon, ouverte à tout serveur ou limitée à une liste.

### En console

Tout se fait aussi en ligne de commande, par exemple :

```bash
docker compose exec app php bin/console app:user:create alice@example.org alice --admin --name="Alice"
printf '%s' 'nouveau-mot-de-passe' | docker compose exec -T app php bin/console app:user:password alice --password-stdin
docker compose exec app php bin/console app:federation:refresh alice --essai
```

La liste complète figure dans la documentation de l'instance (*Commandes console*).
