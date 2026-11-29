# User Guide

How to use Socialize: posting, sharing with your people, following accounts here and in the fediverse.

**Contents**

- [Getting started](#getting-started)
- [Account and settings](#account-and-settings)
- [Posting](#posting)
- [Stories](#stories)
- [Audience groups](#audience-groups)
- [Feed and interactions](#feed-and-interactions)
- [Mentions, hashtags and links](#mentions-hashtags-and-links)
- [Following and followers](#following-and-followers)
- [Notifications](#notifications)
- [Immich and Synology photo libraries](#immich-and-synology-photo-libraries)
- [Instagram](#instagram)
- [Importing your Instagram archive](#importing-your-instagram-archive)
- [With a Mastodon account](#with-a-mastodon-account)
- [Administration](#administration) (administrators)

## Getting started

Socialize is a photo and video network: you post photos, videos and stories, follow accounts and interact with
them through likes and comments. It is part of the **fediverse**: you can follow Mastodon or Pixelfed accounts, and be
followed by them, without them needing an account here.

### Joining the instance

Depending on its administrator's choice, you join an instance with an **invitation** (a link received by email or
passed on otherwise), by **open sign-up** (*Créer un compte*), or with an existing **Mastodon account** (*Mastodon*
tab of the sign-in screen, see [With a Mastodon account](#with-a-mastodon-account)).

A new account can follow, like and comment right away. **Posting** requires the *Publication* permission, granted by
an administrator.

### Signing in

The sign-in screen has two tabs when the instance accepts Mastodon accounts:

- **socialize.example**, for an account created here: your email address or username (`camille` or `@camille`) and your
  password. *Rester connecté* keeps you signed in for 30 days on this device;
- **Mastodon**, for a Mastodon account: your server and your username, without the @ (see
  [With a Mastodon account](#signing-in-with-mastodon)).

The screen reopens the tab last chosen on the device.

### Forgotten password

In the *socialize.example* tab, *Mot de passe oublié ?* asks for the account's email address or username, then emails a
link to choose a new password. The link is valid for one hour and works only once. For a Mastodon account, the
password is changed on its server: *Mot de passe Mastodon oublié ?* leads there.

### Your fediverse address

Your address is `@username@your-instance`. Share it with people on Mastodon or Pixelfed: they type it in their search
to follow you.

### Installing the app

Socialize installs like an app, without any app store:

- on iPhone or iPad, in Safari: *Share › Add to Home Screen*;
- on Android, in Chrome: *Install app* (or *Add to Home screen*);
- on a computer, Chrome and Edge also offer to install it from the address bar.

It then opens full screen and can send [notifications](#on-this-device).

### Finding your way

The **menu** (on the left on a computer, at the bottom and in *Menu* on a phone) leads to the feeds, search, the
*Créer* button, notifications, your profile and the settings. The small **?** next to page titles open the part of
this guide that matches the page.

On a wide screen, the panel icon to the right of the logo (**‹** chevron) reduces the menu, and the one under the
logo (**›** chevron) expands it again; the device remembers your choice. In landscape mode the reduced menu keeps only
the icons (their name shows on hover); in portrait mode each icon keeps its name in small print underneath. On a
tablet in portrait mode the menu is always reduced; on an iPad Pro in portrait mode, reducing it shows the suggestions
column next to the feed.

## Account and settings

Everything is set in *Réglages* (settings), tab by tab.

### Profile

*Réglages › Profil*: display name, biography, profile picture and cover image (4:1 banner). Both images are cropped in
the browser (drag, zoom) and can be repositioned later without uploading them again. The biography accepts mentions
and links.

### Privacy

Two checkboxes in *Réglages › Profil*:

- **Réserver mes listes à mes abonnés**: other visitors only see how many followers and followed accounts you have, not
  the lists.
- **Valider moi-même les demandes d'abonnement**: every new follower, local or from the fediverse, waits for your
  approval before seeing your followers-only posts (see [Follow requests](#follow-requests)). Unticking it
  accepts the pending requests.

### Password

*Réglages › Mot de passe*: enter your current password, then the new one twice (at least 10 characters; a password
known to have leaked is refused). Your other devices and browsers are signed out, this one stays signed in.

Forgot your password: ask an administrator to choose a new one for you.

### Appearance

*Réglages › Apparence*, personal and applied on all your devices:

- **Theme**: light, dark, night violet or automatic (follows the device setting), previewed instantly;
- **Media filter**: off, light, medium or strong. It softens the colors of photos and videos in feeds and grids; post
  pages, the viewer and stories keep the original colors. Your files are never modified.

### Other tabs

- *Groupes*: your [audience groups](#audience-groups);
- *Immich* and *Synology*: your [photo libraries](#immich-and-synology-photo-libraries);
- *Instagram*: [posting to Instagram](#also-posting-to-instagram).

## Posting

The **Créer** button offers *Publication* (post), *Texte* (text) or *Story* (see [Stories](#stories)). It requires the
*Publication* permission, granted by an administrator.

### Creating a post

- Up to **20 photos and videos**, from the device or a connected photo library ([Immich or Synology
  Photos](#immich-and-synology-photo-libraries)). Selections add up; reorder by drag and drop or with ◀ ▶; the magnifier opens a large
  preview; remove a media from the preview.
- **Alt text** for each media: describe the image for people using a screen reader.
- **Caption**, with `#hashtags`, mentions and links (see [Mentions, hashtags and links](#mentions-hashtags-and-links)).
- Optional **location**.
- Optional **content warning**: media stay blurred until someone chooses to see them.

Originals and their metadata are kept; public copies do not contain your GPS position.

### Posting a text

At the top of *Nouvelle publication*, two tabs: **Photos et vidéos** and **Texte**. The Texte tab posts a text alone,
without photo or video, up to 2,200 characters, with `#hashtags`, mentions and links. It puts the text forward and
hides what only media need: music and posting to Instagram. The text already written is kept when switching tabs.

When the text contains a link, the post shows a **preview** of the first one: site, title, description and image of
the page. The image is copied to your instance: visitors load nothing from the linked site.

A text post goes to the fediverse as an ordinary message, readable from Mastodon and other networks.

### Adding music

*Ajouter une musique* searches Creative Commons tracks on Openverse: preview, then choose where the 30-second loop
starts. The track plays while the post is on screen; its credits (title, artist, license) show under the author. Your
favorites come first.

### Visibility

| Visibility | Who sees it | Sent to the fediverse |
| --- | --- | --- |
| *Public* | Everyone, in public feeds | Yes |
| *Non répertorié* (unlisted) | Anyone with the link, not in feeds | No |
| *Abonnés* (followers) | Your accepted followers | Yes |
| *Groupes* (groups) | Followers who belong to the chosen groups (see [Audience groups](#audience-groups)) | No |
| *Privé* (private) | Only you | No |

### After posting

Photos are converted to WebP and videos to MP4 in the background. A post with a video stays *en préparation*
(processing) during the conversion, with its progress on your profile; it then appears by itself.

### Editing, archiving or deleting

From the **⋯** menu of a post:

- **Modifier** (edit): caption, location, visibility, content warning and media;
- **Archiver** (archive): the post leaves your profile and the feeds but stays visible to you in *Archives*; unarchive
  it to bring it back;
- **Supprimer** (delete): permanently, here and in the fediverse.

## Stories

A story is a photo or a video visible for **24 hours**.

### Posting a story

*Créer › Story*: up to 10 photos or videos at once, each one becoming a story. Overlay text and music are optional.
Visibility is chosen as for a post: everyone, your followers or [groups](#audience-groups).

### Watching stories

The stories bar at the top of the feed shows yours first, then the unseen stories of the accounts you follow. Tap on
the right to go to the next one, on the left to go back; press and hold to pause.

You can see who viewed your stories.

### Featuring a story

An expired story moves to your story archive. From *Mes stories*, **feature** it (*à la une*): it then stays on your
profile, under the profile picture, grouped with others under a title of your choice.

- **Several at once**: tick the stories you want (current or archived), pick an existing highlight or
  *Nouvelle story à la une…* with its title, then **Mettre à la une**.
- **Remove a story**: *Retirer de la une* under its thumbnail, or from the highlight's *Modifier* page. The story stays
  in your archive; a highlight left without any story disappears.
- **Edit** a highlight: change its title and its **cover image**, a photo from your device or from your Immich or
  Synology Photos library (cropped to a circle). Without a chosen image, the cover is the most recent story; tick
  *Revenir à la couverture automatique* to go back to it.

## Audience groups

Groups restrict posts and stories to some of your followers: family, close friends…

### Creating a group

*Réglages › Groupes*: create a group, name it and pick its members among your followers. A follower can belong to
several groups, and Mastodon accounts signed in here can be members.

### Posting to a group

When posting, choose the *Groupes* visibility and one or more groups. Members see a *Groupe* badge on the post; only
you see the group names.

Group posts stay on the instance: they are never sent to the fediverse.

Deleting a group makes the posts that only targeted it private.

## Feed and interactions

### The feeds

- **Publications** (home): your posts and those of the accounts you follow, newest first, in three tabs:
  - **Abonnements** (following): all the accounts you follow;
  - **Instance**: the accounts of this instance you follow, and your own posts;
  - **Fédéré** (federated): the fediverse accounts you follow (Mastodon, Pixelfed…);
- **Local** (menu): all public posts of the accounts of this instance, followed or not, to discover new ones.

### Text posts

Posts without photo or video, from here or from the fediverse, show in the feed like the others: the text in place of
the media, cut after six lines (*Afficher plus* expands it), with a preview of their first link. With a content
warning, the text waits until someone chooses to show it.

On a profile, two tabs: **Photos**, the grid of posts with media, and **Textes**, the list of text posts, each with
its count. The profile opens on the one with more posts.

The profile of a fediverse account shows its recent posts, even if nobody follows it here yet, and the follower,
following and post counts given by its instance.

### Likes and comments

- **Like** with the heart or a double tap on the media; the counter shows who liked.
- **Comments** right in the feed or on the post page. The author of a comment, like the author of the post, can delete
  it.

### The post menu

The **⋯** menu opens the post, shares it (link, email, Facebook, Instagram, system share sheet), shows it on its
original instance, and for your own posts edits, archives or deletes it.

### Photos and videos

Videos play muted when on screen; the sound button applies to all of them. If the device blocks autoplay (Low Power Mode on iPhone and iPad), a ▶ button appears on the video: tap it to play. Clicking a photo or a video opens the
full-screen viewer: arrows, keyboard or swipe to move between media.

## Mentions, hashtags and links

In captions, comments and the biography:

| You type | It becomes |
| --- | --- |
| `@name` | a mention of an account of this instance |
| `@name@instance` | a mention of a fediverse account (Mastodon, Pixelfed…) |
| `ig:@name` | a link to an Instagram account |
| `#word` | a hashtag |
| `https://…`, `www.example.org`, `example.org/page` | a link |

### Mentioning an account

In a caption or a comment, suggestions appear as soon as you type `@`: accounts you follow, local accounts, then
fediverse accounts. A second `@` switches to fediverse accounts only, and an unknown full address is looked up on its server. `Esc` closes the
suggestions, `Ctrl+Space` reopens them. Mentioned accounts are notified, here and in the fediverse.

### Links

Web addresses become links, on the page and in the fediverse, with or without `https://`. They are shortened for
display: `https://www.example.org/a/rather/long/page` becomes `example.org/a/rather/long/pag…`. Punctuation after an
address is not part of it.

A `#` or an `@` inside an address is neither a hashtag nor a mention.

## Following and followers

### Finding accounts

*Rechercher* (search) finds accounts by name, or by fediverse address (`@name@instance`). Following a remote account
imports its recent photo and video posts.

### Following an account

*Suivre* (follow) on its profile. If the account approves its followers, the button shows *Demande envoyée* (request
sent) until it agrees; one click cancels the request. Its followers-only posts become visible once the request is
accepted.

### Follow requests

With the *Valider moi-même les demandes d'abonnement* setting (see [Privacy](#privacy)), every
request is notified. The *Demandes* (requests) page, opened from your profile counter or the notification, lists the
pending accounts with **Accepter** (accept) and **Refuser** (refuse). A refused account is not explicitly told; it can
ask again later.

### Managing followers and followed accounts

On your profile, the *abonnés* (followers) and *abonnements* (following) counters open the lists: **Retirer** (remove)
a follower (they are not told) or **Ne plus suivre** (unfollow) an account.

## Notifications

### In the app

*Notifications* lists what concerns you, from here and from the fediverse: likes, comments, mentions and follow
requests. A notification opens the related post or page and is marked as read; it can also be marked as unread or
deleted, one by one or all at once.

Administrators are also told about new accounts: the notification leads to the administration, to grant the account
its rights, or to the profile of a Mastodon account signing in for the first time.

### On this device

*Notifications › Sur cet appareil* turns on notifications on the phone or computer (on iPhone and iPad, after
[installing the app](#installing-the-app)). Each type can be switched off:

- new posts and new stories of the accounts you follow;
- likes and comments on your posts;
- mentions of your account, in a post or a comment;
- follow requests to approve.

The choice applies to every enabled device; *Désactiver* stops them on this one.

In Brave on a computer, enabling fails while *Use Google services for push messaging* is off: turn it on in
`brave://settings/privacy`, restart Brave, then try again.

## Immich and Synology photo libraries

A connected photo library lets you pick the media of a post straight from your albums. Originals are copied with their
metadata (date, location, camera) when posting.

### Immich

*Réglages › Immich*: address of the Immich server and an API key, created in Immich (*Account settings › API keys*)
with the `user.read`, `asset.read`, `asset.view`, `asset.download`, `asset.statistics`, `album.read`, `album.create`
and `albumAsset.create` permissions. The key is encrypted and never shown again.

When creating a post, the **Immich** tab shows the library by day and place, with an album filter and *Aller au* to
jump to a date. A click selects a thumbnail, the magnifier opens a large preview. Posted media can join an Immich album
*Publié sur Socialize*. Live photos are supported.

### Synology Photos

*Réglages › Synology*: address of the Synology server (DSM 7), DSM username and password, and a one-time code if
two-factor authentication is on. Only the opened session is kept, encrypted, never the password.

The **Synology Photos** tab offers the personal space, the shared space and the albums, with the same previews and
selections as Immich. When the session expires, Socialize offers to sign in again.

### Mixing sources

Media from the device, Immich and Synology Photos mix in a single post; caption and location are prefilled from the
library when it has them. The same tabs are used to pick the cover image of a
[highlight](#featuring-a-story).

## Instagram

### Also posting to Instagram

*Réglages › Instagram* connects a **professional** Instagram account (Creator or Business, required by Instagram).
Rules choose for which visibilities *Publier aussi sur Instagram* is ticked in advance, and whether they apply to
stories; the box can still be changed for each post.

Sending happens in the background once the media are ready. Its status shows on the post, with *Réessayer* (retry) if
it failed. The connection needs a Meta app, which the instance administrator may provide.

A post already online and never sent can go afterwards with **Publier sur Instagram** in the **⋯** menu (feed,
profile or post page), or by ticking *Publier aussi sur Instagram* in *Modifier* (edit). If a video was just added,
sending waits until it is ready. Text posts are not sent: Instagram only accepts photos and videos.

### Sharing to Instagram

Without a professional account, **Partager vers Instagram** (**⋯** menu of a post, or *Mes stories*) opens the phone's
share sheet with the photos and videos and copies the caption: paste it in Instagram. On a computer, the files are
downloaded.

### Mentioning an Instagram account

`ig:@name` in a caption becomes a link to that Instagram account, and a real mention in the copy sent to Instagram
(see [Mentions, hashtags and links](#mentions-hashtags-and-links)).

## Importing your Instagram archive

With the *Import Instagram* permission, granted by an administrator, you bring back your whole Instagram history
(*Réglages › Instagram › Importer mon archive*, the settings): posts, carousels, videos, archived posts and stories,
with their original dates. An import in progress is shown there, with a button to resume it.

### Requesting the archive from Instagram

In Instagram: *Accounts Center › Your information and permissions › Download your information*. Choose the **JSON**
format, from the beginning, and at least *Content* (posts, stories). Instagram sends one or more `.zip` files.

### Uploading the archive

Upload the `.zip` files (up to 20 GB in total). The upload is sent in chunks and **resumes** after an interruption.
Private messages are never read.

### Choosing what is imported

Once the archive is analysed, choose the visibility of the import, then, post by post, another visibility,
*Archiver* (archive) or *Ne pas importer* (skip). A default audience group is optional.

### After the import

Posts keep their date, carousels their order; posts archived on Instagram go to your archive and stories to your story
archive. Running an import again creates no duplicates.

Imported public posts are not announced to your fediverse followers, so as not to flood them. In imported captions,
`@name` leads to that account's Instagram profile.

## With a Mastodon account

If the instance allows it, someone who already has a Mastodon account uses Socialize **without creating an account
here**, from the *Mastodon* tab of the sign-in screen.

### Signing in with Mastodon

1. Choose your **server** (for example mastodon.social) and enter your **username**, without the @: `alice` for
   `@alice@mastodon.social`. A full address `@alice@server` works too.
2. *Continuer sur Mastodon* opens your server's page: type your password there, then authorize Socialize.
3. Back here, you are signed in.

The links below the form lead to the chosen server: *Créer un compte Mastodon* and *Mot de passe Mastodon oublié ?*.

### What changes with a Mastodon account

- **Profile**: it shows your Mastodon posts; the profile is edited on your Mastodon server.
- **Feed**: posts of the accounts you follow that the instance knows, local accounts included.
- **Stories**: those of the local accounts you follow.
- **Likes, comments and follows** go through your Mastodon server.
- **Followers**: if your Mastodon account approves its followers itself, requests coming from here are accepted or
  refused in *Demandes*, and a follower is removed from your followers list; your Mastodon server takes care of it.
- **Notifications**: likes, comments, mentions and follow requests coming from here show up in *Notifications*, as for
  a local account; your Mastodon app notifies you as well. Device notifications remain those of your Mastodon app.
- **Appearance**: theme and media filter are chosen here, in *Apparence* (menu); the other settings stay on your
  Mastodon server.
- **Posting**: photos, videos and texts posted from Socialize go to your Mastodon account; the *Texte* tab posts a
  message without media.
- **Instagram import**: possible if an administrator allows it, from *Apparence › Instagram*; the archive is posted
  to your Mastodon account.

Socialize acts with the authorization granted when signing in, never knowing your Mastodon password.

### Creating a Mastodon account

If the administrator set it up, the sign-in screen also offers to create an account on a chosen Mastodon server.

## Administration

The first account created on an instance is an administrator. Administrators find **Administration** in the menu.

### Accounts

*Administration › Comptes* lists the accounts of the instance, administrators flagged, and the signed-in Mastodon
accounts.

- **Create an account**: email, username, display name, password (no minimum length here) and permissions.
- **Permissions**, granted or removed account by account:

| Permission | Allows |
| --- | --- |
| *Publication* | Posting, creating stories, posting from Immich and Synology Photos |
| *Import Instagram* | Importing an Instagram archive (with *Publication*) |

A new account has no permission until an administrator grants it; an administrator has both. You are notified of each
new account.

- **Password**: choose a new one for an account that forgot it, then pass it on; its devices are signed out.
- **Picture and cover** of an account, to replace if needed.
- **Delete** an account, or revoke the access of a signed-in Mastodon account.
- **Date of a post**: editable from the post itself.

### Invitations

*Administration › Invitations* creates a single-use sign-up link, valid for 7 days, sent by email or copied to pass it
on otherwise. It works even when sign-ups are closed; a pending invitation can be revoked.

### Instance block

*Administration › Instance* edits the block shown next to the feeds: a title and Markdown text, with an editing toolbar
(bold, links, lists, images). It suits a welcome note, the instance rules or a contact.

### Server settings

These choices are made in the instance configuration (environment file), then applied on restart:

- `REGISTRATION`: `invite` (by invitation, the default), `open` or `closed`;
- `HOME_LOGIN_ONLY=1`: hide everything from signed-out visitors;
- `MASTODON_LOGIN`: Mastodon sign-in, open to any server or limited to a list.

### From the console

Everything can also be done from the command line, for example:

```bash
docker compose exec app php bin/console app:user:create alice@example.org alice --admin --name="Alice"
printf '%s' 'new-password' | docker compose exec -T app php bin/console app:user:password alice --password-stdin
docker compose exec app php bin/console app:federation:refresh alice --essai
```

The full list is in the instance documentation (*Console Commands*).
