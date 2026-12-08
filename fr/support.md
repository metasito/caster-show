---
layout: page
lang: fr
ref: support
permalink: /fr/support/
title: "Assistance"
description: "Utiliser Caster Show : premiers pas, lecture sur Apple TV, AirPlay et Chromecast, association de l’Apple TV, dépannage, bloqueur de publicités et contact."
lead: "Comment envoyer une vidéo du web sur votre téléviseur, et que faire quand cela ne fonctionne pas."
---

<nav class="toc" aria-label="Sur cette page" markdown="1">
- [Premiers pas](#start)
- [Lire sur une Apple TV](#apple-tv)
- [Lire sur un téléviseur AirPlay](#airplay)
- [Lire sur un Chromecast ou une Google TV](#chromecast)
- [Le téléviseur est introuvable](#not-found)
- [Une vidéo ne démarre pas](#wont-play)
- [Le bloqueur de publicités](#blocker)
- [La confidentialité en bref](#privacy)
- [Contact](#contact)
</nav>

## Premiers pas {#start}

1. Ouvrez Caster Show et allez sur une page contenant une vidéo. Saisissez l’adresse ou touchez **Coller** pour ouvrir un lien que vous avez copié.
2. Touchez le bouton bleu des vidéos dans la barre du bas. Il liste toutes les vidéos de la page, la plus probable en premier.
3. Touchez une vidéo pour ouvrir le lecteur, puis choisissez sous **Lire sur** où la lire : Cet iPhone, Apple TV, AirPlay ou Chromecast.

La première fois, iOS vous demande si Caster Show peut rechercher des appareils sur votre réseau local. Touchez **Autoriser** : sans cela, l’app ne peut pas trouver votre téléviseur.

Votre iPhone ou iPad et le téléviseur doivent être sur le même réseau Wi-Fi.

## Lire sur une Apple TV {#apple-tv}

C’est la meilleure solution. L’Apple TV lit la plupart des vidéos toute seule : vous pouvez quitter l’app, verrouiller l’iPhone ou prendre un appel. Il vous faut une Apple TV avec tvOS 17 ou version ultérieure.

### Installer l’app sur l’Apple TV

Sur l’Apple TV, ouvrez l’**App Store**, recherchez **Caster Show**, téléchargez l’app et ouvrez-la. Elle est gratuite.

### Associer votre iPhone, une seule fois

Ouvrez Caster Show sur l’Apple TV, puis procédez de l’une de ces façons sur l’iPhone :

- **Avec le code.** Dans le lecteur, touchez **Apple TV**, puis votre téléviseur sous **Ajouter une Apple TV**. Le téléviseur affiche un code à quatre chiffres. Saisissez-le sur l’iPhone.
- **Avec le code QR.** Dans le lecteur, touchez **Apple TV**, puis **Scanner le code QR ou saisir l’adresse**, puis **Scanner le code QR sur le téléviseur**, et dirigez l’appareil photo vers le code affiché sur le téléviseur. Ne scannez que le code affiché par votre propre téléviseur.
- **Avec l’adresse.** Sur l’Apple TV, choisissez **Vous ne trouvez pas ce téléviseur ?** pour voir son adresse. Sur l’iPhone, saisissez-la sous **Par adresse**.

Vous pouvez aussi associer un téléviseur sans ouvrir de vidéo : dans **Réglages → Apple TV**, ou avec **Connecter un téléviseur** sur une page de démarrage vide.

Ensuite, l’iPhone se connecte tout seul. Quand une page contient une vidéo et que votre Apple TV est allumée, une carte **Lire sur** portant le nom du téléviseur apparaît en bas de la page : un toucher suffit.

## Lire sur un téléviseur AirPlay {#airplay}

De nombreux téléviseurs connectés (Samsung, LG, Sony et d’autres) et toutes les Apple TV intègrent AirPlay. Dans le lecteur, touchez le bouton **AirPlay** et choisissez votre téléviseur.

- Si le téléviseur n’apparaît pas dans la liste, vérifiez dans ses réglages qu’AirPlay est activé.
- Certaines vidéos passent par l’iPhone pour atteindre le téléviseur (voir [le relais](#relay)). Dans ce cas, laissez Caster Show ouvert et l’iPhone connecté au Wi-Fi.
- AirPlay ne peut pas lire les vidéos DASH ou WebM. Utilisez un Chromecast pour celles-ci.

## Lire sur un Chromecast ou une Google TV {#chromecast}

Dans le lecteur, touchez le bouton **Cast** et choisissez votre appareil. Dès qu’il est connecté, la vidéo y démarre. Les boutons de volume de l’iPhone règlent le volume du téléviseur.

Si votre Chromecast n’apparaît pas, consultez [Le téléviseur est introuvable](#not-found).

## Le téléviseur est introuvable {#not-found}

- **Le même Wi-Fi.** L’iPhone et le téléviseur doivent être sur le même réseau. Un réseau invité isole en général les appareils les uns des autres : utilisez le réseau principal pour les deux. Un VPN sur l’iPhone peut aussi masquer le téléviseur ; désactivez-le et réessayez.
- **Accès au réseau local.** Sur l’iPhone, ouvrez **Réglages → Confidentialité et sécurité → Réseau local** et activez Caster Show. Autorisez aussi l’accès sur l’Apple TV lorsqu’elle le demande.
- **Apple TV.** Ouvrez Caster Show sur l’Apple TV : l’iPhone ne la trouve que tant que l’app y est ouverte. Si elle n’apparaît toujours pas, associez-la avec le code QR ou saisissez son adresse sous **Par adresse**. Cela fonctionne aussi sur les réseaux où les appareils ne se voient pas d’eux-mêmes.
- **Chromecast.** Certains réseaux (hôtels, bureaux, résidences étudiantes, certains réseaux maillés ou invités) bloquent la détection des Chromecast. Si Google Home, sur le même iPhone, ne voit pas non plus le Chromecast, c’est le réseau qui bloque. Utilisez votre propre routeur ou un partage de connexion, ou un autre mode de lecture.
- **Toujours rien.** Redémarrez le téléviseur et le routeur, puis rouvrez Caster Show.

## Une vidéo ne démarre pas {#wont-play}

Le lecteur indique ce qui s’est passé et ce que vous pouvez faire. Les cas les plus courants :

- **DRM.** Les vidéos protégées par DRM, comme celles des services de streaming payants, ne peuvent être ni lues ni envoyées vers un téléviseur par Caster Show.
- **Le site refuse.** Certains sites ne fournissent leur vidéo qu’au navigateur qui a ouvert la page. Caster Show la fait alors passer par l’iPhone. Si le téléviseur ne peut toujours pas la lire, regardez-la sur l’iPhone.
- **La mauvaise vidéo.** Une page contient souvent plusieurs vidéos, dont des publicités. Ouvrez la liste des vidéos et choisissez-en une autre.
- **Aucune vidéo trouvée.** Lancez d’abord la vidéo sur la page : certains sites ne la chargent qu’à ce moment-là. Si la liste reste vide, essayez **Demander le site pour ordinateur** dans le menu de la page (les trois points).
- **Le lien a expiré.** Une vidéo ouverte depuis l’historique n’existe peut-être plus à son ancienne adresse. Caster Show rouvre alors la page pour que vous puissiez la lancer de là.
- **Le format.** AirPlay et l’Apple TV lisent les formats HLS et MP4. Les formats DASH et WebM ne sont lus que par un Chromecast.

### Par l’iPhone (le relais) {#relay}

Certaines vidéos nécessitent des informations que seul le navigateur possède, comme les cookies du site. L’iPhone récupère alors la vidéo et la transmet au téléviseur par votre Wi-Fi. Le lecteur l’indique par **via cet iPhone**. Pendant la lecture, laissez Caster Show ouvert et l’iPhone sur le même Wi-Fi que le téléviseur. Sur une Apple TV, vous pouvez aussi choisir **Essayer via cet iPhone** après un refus.

## Le bloqueur de publicités {#blocker}

Caster Show bloque les publicités, les pop-ups et les redirections. Le bouclier à gauche de l’adresse indique combien d’éléments ont été bloqués sur la page. Touchez-le pour :

- activer ou désactiver le blocage pour tous les sites (**Bloquer pubs et pop-up**) ou pour le site affiché, s’il ne fonctionne pas avec le blocage ;
- masquer un élément qui est passé au travers (**Masquer un élément…**, puis touchez-le) ;
- mettre à jour les listes de filtres (**Mettre à jour**).

Les listes de filtres sont EasyList et EasyList Italy. L’app les télécharge et les renouvelle tous les quelques jours. Aucun bloqueur n’arrête tout.

## La confidentialité en bref {#privacy}

- Pas de compte, pas de publicité de notre part, pas de mesure d’audience de notre part, pas de suivi.
- L’historique, les signets, les onglets et les cookies restent sur votre appareil. Les onglets privés ne laissent aucune trace.
- Vous pouvez désactiver **Enregistrer l’historique des vidéos** dans Réglages → Confidentialité et effacer votre historique avec **Historique → Effacer**.
- L’appareil photo ne sert qu’à scanner le code de votre téléviseur.

Les détails figurent dans la [politique de confidentialité]({% include prefix.html %}privacy/).

## Contact {#contact}

Écrivez à {% include email.html %}. Indiquez si possible le site, le type de téléviseur et le message affiché par le lecteur.

Si nous vous demandons un journal : activez **Réglages → Aide → Mode débogage**, reproduisez le problème, puis partagez le fichier depuis le même écran. Le journal mentionne les sites, pas les adresses complètes, et rien n’est envoyé tant que vous ne le partagez pas.
