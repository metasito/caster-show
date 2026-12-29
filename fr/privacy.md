---
layout: page
lang: fr
ref: privacy
permalink: /fr/privacy/
title: "Politique de confidentialité"
description: "Ce que Caster Show enregistre sur votre appareil, ce qui en sort et qui le reçoit. Pas de compte, pas de mesure d’audience de notre part, pas de suivi."
lead: "Pour les apps Caster Show sur iPhone, iPad, Apple TV, Android et Google TV, et pour ce site."
---

<div class="glance" markdown="1">

## En bref

- Pas de compte, pas de publicité de notre part, pas de mesure d’audience de notre part, pas de suivi. Nous n’exploitons aucun serveur et ne voyons pas ce que vous consultez ou regardez.
- Votre historique, vos signets, vos onglets, vos cookies et vos téléviseurs associés sont enregistrés uniquement sur votre appareil.
- L’app se connecte aux sites que vous ouvrez, à votre téléviseur sur votre propre réseau et aux serveurs des listes de blocage des publicités.
- L’app contient le logiciel Cast de Google, pour Chromecast. Nous avons désactivé sa journalisation analytique. Selon Google, il envoie tout de même à Google des données de diagnostic, la position approximative et, lorsque la liste des appareils de Google est utilisée, des données d’utilisation.
- L’appareil photo ne sert qu’à scanner le code de votre téléviseur. Rien de ce qu’il voit n’est enregistré ni envoyé.
- Si vous nous écrivez, nous n’utilisons votre e-mail que pour vous répondre.
- Sur Android et Google TV, certains points diffèrent, surtout ce qu’envoie le logiciel de Google : voir la [section 11](#android).

</div>

Date : {{ site.privacy_date[page.lang] }}

## 1. Qui est responsable {#controller}

<address>
{{ site.developer_name }}<br>
{{ site.postal_address }}<br>
E-mail : {% include email.html %}
</address>

Le développeur est un particulier établi en Suisse. Il est le responsable du traitement au sens de la loi fédérale suisse sur la protection des données (LPD) et, lorsqu’il s’applique, du règlement général sur la protection des données de l’UE (RGPD). Pour toute question sur cette politique, écrivez à l’adresse ci-dessus.

## 2. Ce qui reste sur votre appareil {#on-device}

Caster Show est un navigateur. Comme tout navigateur, il conserve certaines choses pour être utile, et il les conserve sur votre iPhone ou iPad. Rien de tout cela ne nous est envoyé : nous n’avons aucun serveur pour le recevoir.

- **Pages consultées :** adresse, titre et heure, 5 000 visites au maximum. Les onglets privés ne sont jamais enregistrés.
- **Vidéos lues :** l’adresse de la vidéo, sa page, son titre, l’endroit où vous vous êtes arrêté et l’appareil sur lequel elle a été lue, 200 au maximum. Vous pouvez désactiver cela dans Réglages → Confidentialité → **Enregistrer l’historique des vidéos**. Les onglets privés ne sont jamais enregistrés.
- **Signets et favoris :** 1 000 au maximum.
- **Onglets ouverts :** l’adresse et le titre de 30 onglets au plus, pour les retrouver après un redémarrage. Les onglets privés ne sont pas conservés.
- **Cookies et données de sites :** ce que les sites consultés enregistrent, comme dans tout navigateur. Pour les onglets privés, ils ne sont gardés qu’en mémoire et disparaissent à la fermeture de l’onglet.
- **Réglages et choix par site :** votre moteur de recherche, les sous-titres, les durées de saut ; les sites pour lesquels vous avez désactivé le blocage, demandé la version pour ordinateur ou masqué un élément.
- **Apple TV associées :** le nom du téléviseur, un identifiant aléatoire et une clé secrète. La clé est enregistrée dans le trousseau de l’appareil et n’est pas synchronisée avec iCloud. L’app conserve aussi son propre identifiant aléatoire, grâce auquel un téléviseur associé reconnaît votre appareil, ainsi que le dernier téléviseur utilisé.
- **Listes de blocage :** les listes téléchargées et la date de leur mise à jour.
- **Journal d’activité :** la liste de ce que l’app a fait sur les pages ouvertes, 300 lignes au maximum, en mémoire uniquement. Il disparaît quand l’app se ferme.
- **Journal de débogage :** désactivé par défaut. Si vous activez le mode débogage, l’app écrit un fichier journal (2 Mio au maximum) qui mentionne des sites, mais ni adresses complètes, ni cookies, ni clés. Il reste sur l’appareil tant que vous ne le partagez pas vous-même et, une fois le mode débogage désactivé, il est supprimé 7 jours après la dernière écriture.

**Sur l’Apple TV**, l’app Caster Show enregistre le nom des iPhone et iPad associés avec leurs clés secrètes (dans le trousseau), son propre identifiant aléatoire et le nombre de tentatives d’association échouées. Elle ne tient aucun historique. Les informations d’une vidéo en cours de lecture (voir section 3) sont gardées en mémoire et effacées quand la vidéo s’arrête.

L’historique, l’historique des vidéos, le journal de débogage et les clés des téléviseurs sont exclus des sauvegardes de l’appareil. Les autres données de l’app peuvent faire partie de votre sauvegarde iCloud ou sur ordinateur, si vous en utilisez une ; cela relève de votre relation avec Apple.

## 3. Ce qui quitte votre appareil, et vers qui {#recipients}

### Les sites web et le moteur de recherche

Quand vous ouvrez une page, votre appareil se connecte à ce site et aux services qu’il intègre, comme avec tout navigateur. Ils reçoivent votre adresse IP, des informations sur votre appareil et votre navigateur, ainsi que leurs propres cookies. Ce que vous saisissez comme recherche dans le champ d’adresse est envoyé au moteur de recherche choisi dans les réglages (Google par défaut ; Bing, DuckDuckGo, Ecosia ou Yahoo). L’app bloque sur ces pages de nombreuses publicités et de nombreux traceurs, mais pas tous. Chaque site et chaque moteur de recherche est responsable de ce qu’il fait de ces données ; leurs politiques de confidentialité s’appliquent.

Pour vérifier qu’une vidéo peut être lue, et pour afficher de petites images dans l’historique des vidéos, l’app demande aussi la vidéo et l’image de la page au site qui les héberge.

### Votre téléviseur, sur votre propre réseau

- **Apple TV avec l’app Caster Show.** Lorsqu’il se connecte, votre iPhone indique au téléviseur son nom ainsi que l’identifiant aléatoire et la version de l’app ; ce premier échange n’est pas chiffré. Pour une vidéo que vous lisez, il envoie son adresse, son titre, son site, l’adresse d’une image, vos préférences de sous-titres et d’audio et la position de lecture. Quand un site ne fournit la vidéo qu’à la page qui l’affichait, l’adresse de la page et les cookies du site pour cette vidéo sont également envoyés. Les informations sur la vidéo et les cookies circulent chiffrés, uniquement vers un téléviseur que vous avez associé. Tout reste sur votre réseau. Le téléviseur récupère ensuite lui-même la vidéo auprès du site.
- **AirPlay.** L’app confie la vidéo à iOS, qui l’envoie à l’appareil AirPlay choisi. C’est le logiciel d’Apple qui s’en charge.
- **Chromecast et Google TV.** L’app envoie à l’appareil choisi l’adresse, le titre et le site de la vidéo. Le Chromecast exécute le lecteur de Google et récupère lui-même la vidéo. Voir aussi « Google » ci-dessous.
- **Par l’iPhone (le relais).** Pour certaines vidéos, l’iPhone récupère la vidéo et la transmet au téléviseur. Cette connexion reste à l’intérieur de votre Wi-Fi et n’est pas chiffrée : une autre personne sur le même réseau pourrait voir quelle vidéo est transmise.

La recherche des téléviseurs utilise l’autorisation d’accès au réseau local. Les noms des appareils à proximité servent à afficher la liste et ne sont envoyés nulle part.

### Google (le logiciel Cast) {#google}

Pour trouver et commander les appareils Chromecast, l’app pour iPhone et iPad contient le SDK Cast de Google. Il est chargé au démarrage de l’app. Nous avons désactivé sa journalisation analytique, la partie qui, selon Google, envoie un identifiant d’appareil à chaque envoi de journaux. Selon Google, le logiciel collecte tout de même automatiquement **des données de diagnostic et de performance, la position approximative, et des données d’utilisation lorsque la liste des appareils ou les commandes de Google Cast sont utilisées**. Google s’en sert pour surveiller et améliorer la fiabilité et les performances de son logiciel Cast. Ces données vont directement de votre appareil à Google. Nous ne les recevons pas et ne pouvons pas les voir. L’app Apple TV ne contient pas ce logiciel.

Destinataire : Google LLC, 1600 Amphitheatre Parkway, Mountain View, CA 94043, États-Unis (pour les utilisateurs de l’Espace économique européen et de la Suisse, Google désigne Google Ireland Limited, Gordon House, Barrow Street, Dublin 4, Irlande, comme responsable de ses services). Politique de confidentialité de Google : [policies.google.com/privacy](https://policies.google.com/privacy?hl=fr).

### Les listes de blocage {#lists}

Le bloqueur de publicités utilise les listes de filtres publiques EasyList et EasyList Italy. L’app les télécharge au premier démarrage, puis de nouveau lorsqu’elles ont plus de quatre jours ou lorsque vous touchez « Mettre à jour ». Comme pour tout téléchargement, le serveur reçoit votre adresse IP et les informations techniques de la requête. Rien de ce que vous consultez n’est envoyé.

- `easylist.to`, publié par les auteurs d’EasyList et distribué par Cloudflare, Inc. et GitHub, Inc. (États-Unis).
- `easylist-downloads.adblockplus.org`, exploité par eyeo GmbH, Kunibertsgasse 10, 50668 Cologne, Allemagne ([politique de confidentialité](https://adblockplus.org/privacy)).

### Apple

Vous obtenez les apps sur l’App Store d’Apple, selon la politique de confidentialité d’Apple. Si vous avez accepté sur votre appareil de partager des données d’analyse avec les développeurs d’apps, Apple nous transmet des rapports de plantage et des statistiques d’utilisation sous une forme qui ne vous identifie pas. Nous n’utilisons aucun autre service de rapports de plantage ou de mesure d’audience.

### Quand vous nous écrivez

Si vous nous envoyez un e-mail, nous recevons votre adresse et tout ce que vous écrivez ou joignez, par exemple un journal de débogage que vous avez choisi de partager. Nous ne l’utilisons que pour vous répondre et résoudre le problème. Notre fournisseur de messagerie traite ces messages pour notre compte.

### Ce site

Ce site est hébergé par GitHub Pages (GitHub, Inc., États-Unis). GitHub enregistre l’adresse IP des visiteurs à des fins de sécurité. Le site ne dépose aucun cookie, ne charge rien depuis d’autres serveurs et n’utilise aucune mesure d’audience.

## 4. Pourquoi, et sur quelle base juridique {#basis}

- **Pour faire ce que vous demandez à l’app :** ouvrir des pages, trouver et lire des vidéos, les envoyer à votre téléviseur, bloquer les publicités. Au regard du RGPD, il s’agit de l’exécution du contrat d’utilisation conclu avec vous (art. 6, par. 1, point b).
- **Pour que l’app fonctionne et reste sûre :** le téléchargement des listes de filtres, les diagnostics de Google pour son logiciel Cast, les journaux de sécurité de GitHub pour ce site. Au regard du RGPD, il s’agit de notre intérêt légitime à proposer un produit sûr et qui fonctionne (art. 6, par. 1, point f).
- **Pour vous répondre :** vos e-mails, sur la base de votre demande (art. 6, par. 1, point b) et de notre intérêt légitime à fournir une assistance (art. 6, par. 1, point f).

Les données ne sont enregistrées sur votre appareil, et lues sur celui-ci, que dans la mesure nécessaire aux fonctions que vous utilisez. En droit suisse, nous traitons les données personnelles selon les principes de la LPD : uniquement pour les finalités indiquées ici et sans aller au-delà de ce qu’elles exigent.

Nous ne vendons aucune donnée, n’affichons aucune publicité, n’établissons aucun profil et ne prenons aucune décision automatisée vous concernant.

## 5. Autres pays {#transfers}

Nous n’envoyons nous-mêmes vos données nulle part. Les destinataires cités à la section 3 se trouvent dans les pays suivants :

- **États-Unis :** Google LLC, GitHub, Inc. et Cloudflare, Inc. Google et GitHub déclarent être certifiés au titre des cadres de protection des données Suisse–États-Unis et UE–États-Unis (Data Privacy Framework), que la Suisse et l’UE reconnaissent comme offrant une protection adéquate pour les entreprises certifiées. Lorsque ce n’est pas le cas, les données sont envoyées parce qu’elles sont nécessaires à une fonction que vous avez demandée (art. 17, al. 1, let. b LPD ; art. 49, par. 1, point b RGPD).
- **Allemagne** (eyeo GmbH) et **Irlande** (Google Ireland Limited), qui offrent une protection adéquate selon le droit suisse et appliquent le RGPD.
- **Les sites que vous ouvrez** peuvent se trouver n’importe où dans le monde. C’est vous qui les choisissez.

## 6. Durée de conservation {#retention}

- **Sur votre appareil :** jusqu’à ce que vous les supprimiez, dans les limites indiquées à la section 2. **Historique → Effacer** efface les pages et les vidéos ; vous pouvez aussi supprimer des entrées une à une. La fermeture d’un onglet privé efface ses données. Supprimer l’app efface tout ce qu’elle a enregistré, y compris les cookies. Sur l’Apple TV, supprimer l’app efface les associations.
- **Vos e-mails :** jusqu’au règlement de votre demande, et au plus 12 mois après notre dernière réponse.
- **Google, les serveurs des listes, GitHub et les sites consultés** conservent leurs données aussi longtemps que le prévoient leurs propres politiques. eyeo indique 30 jours pour les journaux de téléchargement.

## 7. Vos droits {#rights}

Vous pouvez nous demander si nous traitons des données vous concernant et en obtenir une copie, les faire rectifier ou effacer, en faire limiter le traitement ou vous y opposer, et recevoir dans un format courant les données que vous nous avez fournies. Au titre du RGPD, vous pouvez aussi retirer votre consentement lorsqu’un traitement repose sur celui-ci. Écrivez à l’adresse indiquée à la section 1. Nous répondons gratuitement, en règle générale dans les 30 jours.

Veuillez noter ce que nous pouvons faire ou non : les seules données personnelles que nous détenons nous-mêmes sont vos e-mails. Vos données de navigation se trouvent sur votre appareil, où vous en avez la maîtrise (section 6). Pour les données détenues par Google, les serveurs des listes ou un site web, adressez-vous à eux.

## 8. Autorités de contrôle {#authorities}

- **Suisse :** Préposé fédéral à la protection des données et à la transparence (PFPDT), Feldeggweg 1, 3003 Berne, [edoeb.admin.ch](https://www.edoeb.admin.ch/fr). Vous pouvez lui signaler une violation présumée.
- **UE et EEE :** vous avez le droit d’introduire une réclamation auprès de l’autorité de protection des données du pays où vous résidez ou travaillez. Les autorités sont répertoriées sur [edpb.europa.eu](https://www.edpb.europa.eu/about-edpb/about-edpb/members_fr).

## 9. Enfants {#children}

Caster Show est un navigateur web généraliste et ne s’adresse pas aux enfants. Il donne un accès libre au web, raison pour laquelle sa classification par âge est élevée sur l’App Store. Nous ne collectons pas sciemment de données concernant des enfants.

## 10. Sécurité {#security}

La liaison entre l’iPhone et l’Apple TV est établie à l’aide d’un code à usage unique ou d’un code QR et est chiffrée dès ce moment. Les clés sont enregistrées dans le trousseau. Les fichiers d’historique sont protégés par le chiffrement de l’appareil. Les journaux ne contiennent jamais de cookies, de clés ni d’adresses complètes.

## 11. Android et Google TV {#android}

Tout ce qui précède vaut aussi pour les apps pour téléphones Android, tablettes Android et Google TV. Quand il est question de l’iPhone, lisez votre téléphone ou votre tablette ; quand il est question de l’app sur Apple TV, lisez l’app sur Google TV. Voici ce qui diffère :

- **Le logiciel Cast de Google.** L’app pour téléphones et tablettes Android contient le SDK Cast de Google pour Android. Selon Google, il collecte des données sur les interactions avec les appareils Cast, sur l’appareil et sur l’app, afin de surveiller l’utilisation et les performances du SDK et de détecter des défauts. Google indique que ces données sont anonymes, chiffrées pendant leur transmission et conservées peu de temps, et que ni le développeur ni l’utilisateur ne peuvent désactiver la collecte ou faire supprimer les données. Le réglage qui désactive la journalisation analytique, mentionné dans la section 3, n’existe que sur iPhone et iPad. Le logiciel ne démarre que sur les appareils dotés des services Google Play. L’app pour Google TV ne le contient pas.
- **Scanner le code.** L’app n’a pas accès à la caméra. Quand vous choisissez de scanner le code affiché sur votre télé, le lecteur de codes de Google, qui fait partie des services Google Play, s’ouvre et ne remet à l’app que le texte du code. Selon Google, ce lecteur traite l’image sur l’appareil et envoie à Google des données techniques à des fins de diagnostic et de statistiques d’utilisation, qui peuvent comprendre un identifiant de cette installation de l’app.
- **Les pages.** Les pages web sont affichées par Android System WebView. Pour signaler les sites dangereux, il peut utiliser la navigation sécurisée de Google (Safe Browsing), qui compare les adresses à des listes de menaces connues. Nous avons demandé à WebView de ne pas envoyer ses propres statistiques d’utilisation à Google.
- **Les Smart TV sans notre app (DLNA).** Tant que la liste des téléviseurs est ouverte, l’app demande sur votre réseau Wi-Fi quels téléviseurs sont présents. Celui que vous choisissez reçoit le titre de la vidéo et une adresse sur votre téléphone, et votre téléphone lui transmet la vidéo. Cette connexion reste dans votre réseau et n’est pas chiffrée.
- **Les téléviseurs associés.** Quand elle se connecte, l’app indique au téléviseur le nom de votre téléphone tel qu’il est réglé dans Android, un identifiant aléatoire et la version de l’app ; ce premier échange n’est pas chiffré. Tout ce qui concerne la vidéo est ensuite chiffré, comme décrit dans la section 3.
- **L’heure.** Pour certains flux en direct, le lecteur demande l’heure exacte au serveur de temps de Google (`time.android.com`). Ce serveur reçoit votre adresse IP.
- **Où les données sont conservées.** Les clés des téléviseurs et téléphones associés sont chiffrées avec une clé de l’Android Keystore. Les données de l’app ne font pas partie de la sauvegarde d’Android et ne sont pas copiées sur un nouvel appareil. Désinstaller l’app les supprime.
- **Google Play.** Vous obtenez les apps sur Google Play, selon la politique de confidentialité de Google. Si vous avez accepté sur votre appareil de partager des données d’utilisation et de diagnostic, Google nous transmet des rapports de plantage et des statistiques sous une forme qui ne vous identifie pas. Nous n’utilisons aucun autre service de rapports de plantage ou de mesure d’audience.

## 12. Modifications {#changes}

Lorsque l’app ou le droit évolue, nous mettons à jour cette politique et la date indiquée en haut. La version en vigueur se trouve toujours sur cette page.
