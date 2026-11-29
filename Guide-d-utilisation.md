# Guide d'utilisation

Utiliser Socialize : publier, partager avec ses proches, suivre des comptes d'ici et du fédivers.

**Sommaire**

- [Premiers pas](#premiers-pas)
- [Compte et réglages](#compte-et-réglages)
- [Publier](#publier)
- [Stories](#stories)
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

### Mot de passe oublié

Dans l'onglet *socialize.example*, *Mot de passe oublié ?* demande l'adresse e-mail ou le nom d'utilisateur du compte,
puis envoie par e-mail un lien pour choisir un nouveau mot de passe. Ce lien est valable une heure et ne sert qu'une
fois. Pour un compte Mastodon, le mot de passe se change sur son serveur : *Mot de passe Mastodon oublié ?* y mène.

### Votre adresse dans le fédivers

Votre adresse est `@nom@votre-instance`. Donnez-la à vos proches sur Mastodon ou Pixelfed : ils la saisissent dans
leur recherche pour vous suivre.

### Installer l'application

Socialize s'installe comme une application, sans passer par un magasin d'applications :

- sur iPhone ou iPad, dans Safari : *Partager › Sur l'écran d'accueil* ;
- sur Android, dans Chrome : *Installer l'application* (ou *Ajouter à l'écran d'accueil*) ;
- sur ordinateur, Chrome et Edge proposent aussi de l'installer depuis la barre d'adresse.

Elle s'ouvre alors en plein écran et peut envoyer des [notifications](#sur-cet-appareil).

### Se repérer

Le **menu** (à gauche sur ordinateur, en bas et dans *Menu* sur téléphone) mène aux fils, à la recherche, au bouton
*Créer*, aux notifications, à votre profil et aux réglages. Les petits **?** à côté des titres ouvrent la partie de
cette aide qui correspond à la page.

Sur un écran large, l'icône de panneau à droite du logo (chevron **‹**) réduit le menu, et celle sous le logo
(chevron **›**) l'agrandit ; l'appareil s'en souvient. En paysage, le menu réduit ne garde que les icônes (leur nom
s'affiche au survol) ; en portrait, chaque icône garde son nom en petit dessous. Sur une tablette en portrait, le menu
est toujours réduit ; sur un iPad Pro en portrait, le réduire fait apparaître la colonne des suggestions à côté du fil.

## Compte et réglages

Tout se règle dans *Réglages*, onglet par onglet.

### Profil

*Réglages › Profil* : nom affiché, biographie, photo de profil et image de couverture (bandeau 4:1). Les deux images
se recadrent dans le navigateur (glisser, zoomer) et se repositionnent plus tard sans les renvoyer. La biographie
accepte les mentions et les liens.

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

- **Modifier** : légende, lieu, visibilité, avertissement et médias ;
- **Archiver** : la publication quitte le profil et les fils mais reste visible pour vous dans *Archives* ; elle
  revient en la désarchivant ;
- **Supprimer** : définitivement, ici et dans le fédivers.

## Stories

Une story est une photo ou une vidéo visible **24 heures**.

### Publier une story

*Créer › Story* : jusqu'à 10 photos ou vidéos à la fois, chacune devenant une story. Un texte superposé et une musique
sont facultatifs. La visibilité se choisit comme pour une publication : tout le monde, vos abonnés ou des
[groupes](#groupes-dabonnés).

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
  - **Instance** : les comptes de cette instance que vous suivez, et vos propres publications ;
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
de la voir sur son instance d'origine, et pour vos publications de la modifier, l'archiver ou la supprimer.

### Photos et vidéos

Les vidéos se lisent sans le son quand elles sont à l'écran ; le bouton du son vaut pour toutes. Si l'appareil bloque la lecture automatique (mode économie d'énergie sur iPhone et iPad), un bouton ▶ apparaît sur la vidéo : touchez-le pour la lancer. Un clic sur une photo
ou une vidéo ouvre la visionneuse plein écran : flèches, clavier ou balayage pour passer d'un média à l'autre.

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

*Notifications* liste ce qui vous concerne, d'ici et du fédivers : « J'aime », commentaires, mentions et demandes
d'abonnement. Une notification ouvre la publication ou la page concernée et se marque lue ; elle peut aussi être
marquée non lue ou supprimée, une à une ou toutes ensemble.

Les administrateurs sont aussi prévenus des nouveaux comptes : la notification mène à l’administration, pour accorder
ses droits au compte, ou au profil d’un compte Mastodon qui se connecte pour la première fois.

### Sur cet appareil

*Notifications › Sur cet appareil* active les notifications du téléphone ou de l'ordinateur (sur iPhone et iPad, après
avoir [installé l'application](#installer-lapplication)). Chaque type peut être coupé :

- nouvelles publications et nouvelles stories des comptes suivis ;
- « J'aime » et commentaires sur vos publications ;
- mentions de votre compte, dans une publication ou un commentaire ;
- demandes d'abonnement à valider.

Le réglage vaut pour chaque appareil activé ; *Désactiver* l'arrête sur celui-ci.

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
  *Notifications*, comme pour un compte d'ici ; votre application Mastodon vous prévient aussi. Les notifications
  sur l'appareil restent celles de votre application Mastodon.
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
