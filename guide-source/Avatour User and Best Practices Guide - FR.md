# Avatour User and Best Practices Guide

## 1. À l'attention de tous les utilisateurs d'Avatour {#for-all-avatour-users}

Si vous découvrez Avatour, les ressources suivantes vous proposeront une introduction utile à la plateforme et à ses fonctionnalités :

1. [Vidéo « Comment fonctionne Avatour »](https://avatour.com/how-it-works)  
Un bref aperçu des principales fonctionnalités d'Avatour et de la manière dont la plateforme permet une collaboration à distance immersive.
2. [FAQ](https://avatour.com/faqs)  
Réponses aux questions fréquemment posées.
3. [Glossaire](https://avatour.com/glossary)  
Définitions des termes et concepts clés d’Avatour fréquemment utilisés.
4. Site web  
Consultez en particulier la rubrique [Fonctionnalités d’Avatour](https://avatour.com/features) ainsi que les sections dédiées aux cas d’utilisation et aux secteurs d’activité pour découvrir comment Avatour peut répondre à vos besoins spécifiques.

> **Vidéos à 360° et 2D :** Avatour est conçu pour les vidéos à 360°, mais les vidéos 2D sont également entièrement prises en charge, qu’elles soient en direct ou enregistrées. Vous pouvez organiser des réunions avec une caméra standard, telle qu’un smartphone, importer des vidéos 2D depuis n’importe quelle caméra et utiliser les fonctionnalités de collaboration et d’IA avec celles-ci. Seules quelques fonctionnalités spécifiques à la vidéo à 360°, telles que les indicateurs de point de vue (POV), ne s’appliquent pas à la vidéo 2D.

## 2. Types d'utilisateurs d'Avatour  {#avatour-user-types}

### 2.1 Participants à la réunion (aucun compte requis)
Les utilisateurs peuvent rejoindre la réunion sans créer de compte Avatour. Exception : si l'organisateur a coché l'option « Authentification requise » dans les paramètres de la réunion (voir également 4.2.1 Paramètres des espaces de travail et des réunions) — par exemple, pour autoriser uniquement les collaborateurs internes à se connecter via l'authentification unique (SSO) —, l'invitation du calendrier indiquera que les participants doivent se connecter pour s'authentifier.

Les utilisateurs accèdent à la réunion comme suit :

- Ils reçoivent un lien vers la réunion de la part de l’organisateur.
- Ils saisissent un mot de passe de réunion si l’organisateur en a activé un.
- Les participants peuvent rejoindre la réunion sans compte Avatour, sauf si celle-ci est restreinte et nécessite une connexion pour s’authentifier.

#### 2.1.1 Participant 

- Peut rejoindre la réunion et interagir pleinement (webcam, microphone, chat et fonctionnalité de présentation).
- 20 participants interactifs maximum par réunion.

#### 2.1.2 Spectateur

- Peut suivre la réunion et participer uniquement via le chat.
- Ne peut pas partager de vidéo, utiliser un microphone, faire une présentation, lire/mettre en pause des ressources ni capturer d’instantanés.
- Maximum de 10 spectateurs par réunion.
- En comptant les participants, une réunion peut accueillir jusqu’à 30 personnes.
- Les spectateurs ont besoin d’un lien de réunion réservé aux spectateurs (voir également 4.2.1 Paramètres des espaces de travail et des réunions)

### 2.2 Utilisateurs enregistrés

Les utilisateurs enregistrés disposent d’un compte Avatour. Les comptes sont créés de l’une des manières suivantes :

- **Invitation par un administrateur :** lors de la mise en place, Avatour configure un **tenant dédié** pour l’organisation et crée un ou plusieurs **comptes d’administrateur**. Les administrateurs peuvent ensuite **inviter des utilisateurs** au sein de l’organisation et les affecter à des **groupes**, qui définissent leur rôle sur la plateforme (Invité, Hôte ou Administrateur). Les utilisateurs invités reçoivent un **lien d’inscription** pour finaliser la configuration de leur compte et définir un mot de passe.  
- **Invitation par un hôte :** Les hôtes peuvent ajouter des utilisateurs en tant que **collaborateurs éditeurs** à un espace de travail. Cela utilise une **licence d’hôte** et garantit à l’utilisateur un accès de niveau hôte.  
- **Provisionnement automatique via SSO (niveaux Entreprise/Business uniquement) :** Les comptes peuvent être créés automatiquement par le fournisseur d’identité (IdP). Par défaut, les comptes provisionnés via SSO sont ajoutés au **groupe Invité**, sauf si cette règle est remplacée par des **mappages de groupes SAML**. Les administrateurs peuvent toujours inviter des utilisateurs et leur attribuer directement une appartenance à un groupe, même lorsque le SSO est activé.

**Résumé :**  

Les utilisateurs enregistrés et leur appartenance à des groupes peuvent être gérés de plusieurs façons :

- **Gestion par l’administrateur :** un administrateur dans la console Avatour peut créer des utilisateurs et les affecter à des groupes, ce qui définit leur rôle sur la plateforme (Invité, Hôte ou Administrateur).  
- **Provisionnement par SSO :** pour les clients des niveaux « Enterprise » ou « Business » ayant activé le SSO, le fournisseur d’identité (IdP) peut automatiquement provisionner des comptes et attribuer des appartenances à des groupes, ce qui définit le rôle de l’utilisateur sur la plateforme.  
- **Utilisateurs invités par un hôte :** les hôtes peuvent inviter d’autres utilisateurs en tant que collaborateurs « Éditeur » dans des espaces de travail spécifiques. L’attribution du rôle de collaborateur « Éditeur » consomme une licence d’hôte.

**Bonnes pratiques recommandées (clients Enterprise) :**  
Pour les organisations prévoyant un grand nombre d’utilisateurs devant accéder à Avatour, il est recommandé d’**intégrer l’authentification unique (SSO)** et de gérer les utilisateurs et les appartenances à des groupes depuis l’**IdP**. Cette approche rationalise la création de comptes, l’affectation aux groupes et la gestion des licences, ce qui réduit la charge administrative et garantit un contrôle d’accès cohérent.

#### 2.2.1 Utilisateurs invités

- Ajoutés au **groupe Invités**.  
- Peuvent **consulter les ressources** au sein des espaces de travail où ils ont été ajoutés en tant que **collaborateurs « Viewer »**.  
- Ne peuvent pas créer d’espaces de travail, organiser de réunions ni mettre en ligne de contenu.  
- Les comptes invités provisionnés via le SSO **s’authentifient via l’IdP** ; aucun mot de passe géré par Avatour n’est requis.

---

#### 2.2.2 Utilisateurs sous licence (accès à la console Web)

##### Utilisateurs hôtes (groupe : Hôte)

- Peuvent créer/gérer des espaces de travail, inviter des collaborateurs dans un espace de travail, **animer des réunions en direct**, mettre en ligne des **captures rapides**.  
- Ont accès au **tableau de bord de l’animateur** et à l’**Avatour 360° Camera App** sur les caméras 360° prises en charge.  
- Peuvent utiliser l’**Avatour Camera Control App** pour iOS et Android afin de contrôler une Pano X V2 à distance, ou pour capturer et mettre en ligne des contenus avec une Insta360 (voir section 5.4).  

##### Utilisateurs administrateurs (groupe : Admin)

- Dispose de toutes les fonctionnalités de l’hôte, ainsi que de l’administration complète des comptes.

**Les privilèges supplémentaires de l’administrateur comprennent :**

**Gestion des comptes**  

- Créer de nouveaux utilisateurs et les affecter à des groupes.
- Réinitialiser les mots de passe lorsqu’ils sont gérés par Avatour (non applicable lorsque l’authentification unique (SSO) est activée). 
- Promouvoir des utilisateurs « Invités » au statut d’« Hôte ».  
- Désactiver des utilisateurs (les comptes « Admin » doivent d’abord être convertis en comptes « Hôte » avant d’être supprimés).  
- Transférer des ressources d’un utilisateur « Hôte » à un autre lors de la suppression.

**Paramètres**  

- Configurer les **paramètres de sécurité à l’échelle de l’organisation** pour les ressources, les espaces de travail et les réunions hébergés sur la plateforme (par exemple, si un hôte doit être présent pour démarrer une réunion, si les visages doivent être floutés sur toutes les vidéos mises en ligne sur la plateforme).  
- Activer ou désactiver les **fonctionnalités d’IA** ou l’**enregistrement**.  
- Appliquer l’identité visuelle de l’entreprise de manière cohérente sur l’ensemble de la plateforme si un **domaine personnalisé** est configuré.
  

**Ressources et analyses** 
 
- Afficher toutes les ressources mises en ligne par n’importe quel utilisateur de l’organisation.  
- Analyser l’utilisation de la plateforme au sein de l’organisation.

---

#### 2.2.3 Autorisations des collaborateurs d’un espace de travail

Les autorisations d’un espace de travail définissent ce qu’un utilisateur peut faire **au sein d’un espace de travail spécifique**. Elles sont distinctes de l’appartenance à un groupe au niveau de la plateforme (Invité, Hôte, Administrateur).

- **Collaborateur « Éditeur » :** les utilisateurs disposant de cette autorisation peuvent :
    - Gérer les ressources (télécharger, supprimer, flouter les visages, générer des résumés)  
    - Gérer les paramètres des réunions (activer/désactiver l’enregistrement, autoriser ou exclure des participants) 
 - Planifier et animer des réunions en direct 
 - Générer des rapports à partir de modèles prédéfinis 
 - Ajouter ou supprimer des collaborateurs de l’espace de travail  

- **Collaborateur « spectateur » :** les utilisateurs disposant de cette autorisation ont un accès en lecture seule aux ressources de l’espace de travail. Ils **ne peuvent pas modifier les ressources, gérer les réunions ni gérer les collaborateurs**, mais ils **peuvent créer des notes sur les ressources**. 
  
## 3. Pour les participants aux réunions à distance et les visiteurs de l'espace de travail {#for-remote-meeting-participants-and-workspace-visitors}

Avatour permet aux utilisateurs de collaborer de deux manières principales :

- **Rejoindre une réunion Avatour (collaboration synchrone) :**  
  Vous pouvez recevoir une **invitation via votre agenda** pour rejoindre une réunion Avatour. Pendant la réunion, les participants peuvent effectuer une **visite à distance en direct** ou examiner ensemble des ressources de manière synchrone.

- **Visiter un espace de travail (collaboration asynchrone) :**  
  Vous pouvez également être invité en tant que **collaborateur d’un espace de travail** pour examiner des ressources **de manière asynchrone** (à votre convenance).

### 3.1 Comment rejoindre une réunion Avatour et visiter un espace de travail Avatour {#how-to-join-an-avatour-meeting-and-visit-an-avatour-workspace}
#### 3.1.1 Tout appareil à « écran plat » équipé d’un navigateur Web {#any-flat-screen}
Vous pouvez rejoindre une réunion Avatour depuis **n’importe quel ordinateur de bureau ou portable, smartphone ou tablette** à l’aide d’un navigateur Web.  

##### Rejoindre une réunion Avatour

> **Remarque :** pour rejoindre une réunion Avatour, vous devez **accorder l'autorisation d'utiliser le microphone**. Veuillez accepter toutes les demandes d'autorisation de votre navigateur.

1. **Via une invitation de calendrier (recommandé) :** 
 - Vous recevrez généralement une **invitation de calendrier** contenant un **lien de participation direct** (par exemple : `https://avatour.live/join?s=xxxxx`).  
    - En cliquant sur ce lien, le **code de réunion à 5 caractères** s’affichera automatiquement et vous serez redirigé vers la réunion.
    - **Authentification requise :** certaines réunions sont réservées aux utilisateurs enregistrés. Dans ce cas, l’invitation indiquera que vous devez **vous connecter pour accéder à la réunion**.  
    - **Réunions protégées par mot de passe :** certaines réunions peuvent nécessiter un mot de passe. Dans ce cas, l’invitation inclura le mot de passe que vous devrez saisir pour rejoindre la réunion.

2. **Via le code de réunion :**  
    - Si l’organisateur vous communique séparément un **code de réunion à 5 caractères**, rendez-vous sur [https://avatour.live/join](https://avatour.live/join), saisissez votre **nom** et le **code de réunion**, puis rejoignez la réunion.  
    - Si la réunion est **protégée par un mot de passe**, saisissez le mot de passe fourni par l’organisateur. 
 - Si la réunion nécessite une **authentification**, vous devrez **vous connecter à votre compte Avatour** avant de rejoindre la réunion.

> **Astuce n° 1 :** si votre caméra ou votre micro ne fonctionne pas, il se peut qu’ils soient utilisés par une autre application (par exemple Microsoft Teams ou Zoom). Fermez toutes les applications susceptibles d’utiliser votre caméra ou votre micro, puis quittez la réunion Avatour et rejoignez-la à nouveau.  

> **Astuce n° 2 :** Si vous ne parvenez toujours pas à rejoindre la réunion, effectuez ce test : [https://avatour.live/test](https://avatour.live/test).  
> Ce test permet de déterminer si votre **pare-feu d’entreprise ou votre réseau** bloque l’accès, et vous fournira des informations utiles pour orienter vos échanges avec votre équipe informatique.  

> **Astuce n° 3 :** Vous n’avez pas besoin d’une application pour rejoindre une réunion Avatour : connectez-vous simplement depuis votre navigateur web. L’**Avatour Camera Control App** pour iOS et Android est destinée aux opérateurs de caméra : utilisez-la pour contrôler une Pano X V2 à distance, ou pour capturer et mettre en ligne des vidéos avec une Insta360 (voir section 5.4).

##### Accéder à un espace de travail Avatour (sans rejoindre une réunion Avatour)

Vous pouvez accéder à un espace de travail de différentes manières :

- **Espace de travail public :**  
  Si l’espace de travail est public, le lien est directement accessible — aucune connexion n’est requise.

- **Espace de travail restreint :**  
  Si l’espace de travail est restreint, vous devez être ajouté en tant que **collaborateur** avec des droits d’**éditeur** ou de **lecteur**.

    1. Lorsque vous serez ajouté en tant que collaborateur, vous recevrez une **notification par e-mail** contenant un lien vers l’espace de travail.
    2. Cliquez sur le lien figurant dans l’e-mail pour ouvrir l’espace de travail. Si vous n’êtes pas encore connecté, vous serez invité à **vous connecter ou à vous inscrire**.
    3. Une fois connecté, l’espace de travail s’ouvrira automatiquement.

  Vous pouvez également vous connecter à l’adresse [https://avatour.live/login](https://avatour.live/login) et accéder à l’espace de travail depuis votre **liste d’espaces de travail**.

#### 3.1.2 Casque VR {#vr-headset}
Vous pouvez rejoindre une réunion et visiter un espace de travail à partir d’une gamme de casques Meta et Pico compatibles. Pour ce faire : 

1. Installez notre application Avatour depuis la boutique d'applications de réalité virtuelle de votre choix : [Comment installer l'application Avatour VR](https://avatour.com/support/which-vr-headsets-can-i-use-with-avatour)
2. Lancez notre application et saisissez le code de la réunion ou sélectionnez un espace de travail pour rejoindre une réunion. Pour plus d’informations sur l’utilisation de notre application VR, consultez notre article de la base de connaissances [ici](https://avatour.com/support/what-features-are-available-to-vr-guests).

### 3.2 Outils de collaboration pour les réunions et les espaces de travail {#meeting-tools}

Avatour permet la collaboration dans deux contextes principaux :

1. **Réunions (synchrones) :** collaborez en temps réel avec d’autres participants, notamment lors de visites de sites en direct ou pour examiner ensemble des contenus enregistrés.  
2. **Espaces de travail (asynchrones) :** examinez les contenus et interagissez avec eux à votre rythme, 24 h/24 et 7 j/7.

Les **outils de collaboration sont globalement similaires** entre les réunions et les espaces de travail, avec quelques différences liées au contexte synchrone ou asynchrone.

#### 3.2.1 Organisation de l’interface

L’interface d’Avatour s’articule autour de trois zones principales :

- **Panneau de gauche** – Ressources de l’espace de travail et outils d’accompagnement  
- **Zone centrale** – Zone d’affichage principale pour la vidéo en direct, les ressources et le tableau de bord de l’espace de travail  
- **Panneau de droite** – Informations contextuelles, telles que les participants, les réunions ou le chat  

La plupart des interactions sont lancées à partir du **menu inférieur**.  
Cliquer sur une option du menu ouvre un **panneau latéral** à gauche ou à droite de l’écran, tandis que le **canevas central** reste la zone d’affichage principale.

---
#### 3.2.2 Exemple d’affichage d’une réunion

Voici un exemple d’affichage dans une réunion Avatour :

![Interface utilisateur d’une réunion Avatour avec le panneau des ressources, le canevas vierge et le panneau des participants](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-assets-blank-participants.png)  
*Réunion Avatour avec le panneau « Ressources » (à gauche), le canevas (au centre) et le panneau « Participants » (à droite)*

---

#### 3.2.3 Exemple de vue « Espace de travail »

Voici un exemple de vue « Espace de travail » :

![Espace de travail Avatour avec le panneau Ressources, le canevas vierge et le panneau Réunions](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-assets-blank-meetings.png)  
*Espace de travail Avatour avec le panneau Ressources (à gauche), toile (au centre) et panneau « Réunions » (à droite)*

---

#### 3.2.4 Présentation du menu inférieur

Le menu inférieur permet d’accéder aux commandes et aux panneaux principaux de l’interface :

**Menu inférieur de la réunion**  

![Menu inférieur de la réunion Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-bottom-menu.png)  
*Menu inférieur de la réunion Avatour*

- **Ressources** – Consultez les fichiers de l’espace de travail, notamment les vidéos enregistrées, les images, les captures d’écran et les PDF. 
- **Chat** – Envoyez des messages à tous les participants à la réunion.  
- **Caméra** – Activez ou désactivez votre webcam.  
- **Microphone** – Activez ou désactivez votre micro.  
- **Présenter** – Présentez un élément, votre bureau ou le flux de votre webcam (voir la section « Présenter » ci-dessous).  
- **Outils de l’animateur** (animateurs uniquement) : 
 - **Verrouiller la vue** – Verrouillez la vue pour tous les participants.  
    - **Couper le son de tous** – Coupez le son de tous les participants.  
- **Passer en plein écran** – Affichez l’onglet de la réunion en plein écran.  
- **Quitter la réunion** – Quittez la réunion.  
- **Démarrer l’enregistrement** – Utilisez ce bouton pour démarrer et arrêter manuellement l’enregistrement pendant une réunion. Il est également possible d’enregistrer automatiquement les réunions si l’option **« Démarrer automatiquement l’enregistrement »** est activée dans les paramètres de l’espace de travail. Dans les deux cas, les enregistrements sont sauvegardés dans les ressources de l’espace de travail.
- **Carte** – Ouvrez ou fermez le panneau de carte pour visualiser le déplacement de la caméra pour les ressources dotées d’un tracé GPS. En cliquant sur un emplacement, vous accédez directement au point exact de la vidéo. La carte se met à jour en temps réel au fur et à mesure de la lecture de la vidéo. Les notes s’affichent également sur la carte.
- **Participants** – Ouvrez ou fermez le panneau des participants.  
- **Infos sur la réunion** – Consultez le code de la réunion, le lien vers la réunion et accédez aux tutoriels associés.  

![Informations sur la réunion Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-info-side-pane.png)  
*Panneau latéral « Informations sur la réunion Avatour »*

- **Paramètres** – Réglez les paramètres de langue, audio et vidéo. Pour les réunions vidéo en direct à 360°, utilisez **Afficher le débit binaire** pour surveiller les statistiques de connexion.

> Astuce : envoyez le lien de la réunion ou ajoutez-le à un événement de calendrier pour inviter les participants.

---

##### Menu « Présenter »

L’option **Présenter** dans le menu inférieur de la réunion vous permet de partager du contenu avec tous les participants.

- **Caméra** – Partagez la caméra de votre appareil (ordinateur portable, smartphone, etc.). Cette fonction peut également être utilisée lors d’une visioconférence en direct à 360° pour superposer une vue secondaire permettant de montrer des gros plans ou des détails spécifiques. Lorsque vous partagez la caméra d’un smartphone (avant ou arrière), les participants à distance peuvent utiliser le zoom du smartphone et activer ou désactiver la lampe torche.
- **Bureau** – Partagez l’écran de votre bureau avec tous les participants.  
- **Ressource** – Présentez une ressource depuis l’espace de travail. La sélection d’une ressource ouvre la **barre d’outils Ressource**, qui fournit des commandes de lecture et des outils de collaboration spécifiques à la ressource présentée.

##### Barres d’outils « Ressource » et « Live 360° » lors des réunions

Lorsque vous présentez une ressource lors d’une réunion, la **barre d’outils « Ressource »** apparaît au-dessus de la zone de travail. Voici les outils et les éléments de menu disponibles lors de la <u>présentation d’une ressource lors d’une réunion</u> – expliqués de gauche à droite.

![Menu Avatour lors de la présentation d’un élément dans une réunion](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting.png) *Menu Avatour lors de la présentation d’un élément dans une réunion*

Lorsqu'une vidéo à 360° en direct est diffusée en streaming lors d'une réunion, ce menu s'affiche au bas de la zone de travail.

<img src="https://res.cloudinary.com/avatour/image/upload/c_fill,g_auto,w_600,h_120/avatour-screenshot-live360video-menu-meeting_cguwzb.png" alt="Menu Avatour avec vidéo 360° en direct lors d’une réunion" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Menu Avatour avec vidéo en direct à 360° lors d’une réunion*

Voici une description de tous les éléments affichés dans les menus ci-dessus.

- **Chronologie vidéo / Barre de progression** – Affiche la progression de la vidéo avec des notes et des thèmes clés extraits de l’audio. Cliquez sur une note ou un thème pour passer à ce moment précis et ouvrir la note. Comprend les commandes **Lecture / Pause**.   
- **Instantané** – Permet de capturer une image à 360° ou en 2D à partir d’un fichier ou d’un flux en direct. Lors d’une réunion vidéo en direct à 360°, il est possible de prendre un instantané à 360° « SuperFreeze ». Il s’agit d’un instantané à haute résolution (6k) pour lequel le flux en direct est mis en pause afin d’utiliser la caméra pendant quelques secondes pour prendre cet instantané. Le caméraman doit également autoriser la prise d’un instantané SuperFreeze.  
- **Spotlight** – Met en évidence une zone spécifique pour tous les participants pendant les sessions en direct.  
- **Afficher/Masquer le point de vue (POV)** – Affichez la direction du regard de chaque participant dans la vidéo à 360°.  
- **Notes** – Créez des notes associées à des moments et des positions spécifiques dans un fichier ou pendant un flux vidéo en direct. (N.B. : lors d’un flux en direct, un élément = instantané sera automatiquement créé pour capturer la note) 

>**Les notes** sont essentiellement des conversations permettant une collaboration directement au sein d’un élément, en fournissant le contexte visuel complet. Chaque note possède un auteur et peut être classée (Observation, Problème, Action, Recommandation), suivie par statut (Ouverte → En cours → Résolue), attribuée à un responsable et partagée via des liens directs. Si le fichier dispose d’un tracé GPS, les notes affichent également les coordonnées GPS. Les notes peuvent également être déplacées vers une autre position (faites glisser l’icône de la note pour modifier sa position) et déplacées sur la timeline (avancez ou reculez sur la timeline). Vous pouvez également joindre un fichier à une réponse dans une note. Les notes peuvent être créées (1) en cliquant sur l’icône de note dans le menu en bas de l’écran (le curseur change alors d’aspect et vous pouvez créer la note dans l’élément ou le flux en direct) et (2) à l’aide de l’IA, à partir des informations vocales contenues dans un élément.

  ![Note Avatour et filtre de notes](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-notes-and-filters.png) *Notes Avatour et filtres de notes*

>**Notes générées par l’IA : commandes vocales** – Elles sont générées automatiquement à l’aide de commandes vocales explicites telles que « insérer une note », « prendre une note » ou « créer une note » lors de l’enregistrement de la ressource. Ces notes apparaissent ensuite sur la timeline et doivent être **positionnées et finalisées** par l’utilisateur. L’IA aide également à positionner la note en essayant de trouver le ou les objets mentionnés.

  ![Notes Avatour – Générées par commande vocale](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-notes-voice-command-generated.png) *Notes Avatour – Générées par commande vocale*

>**Notes générées par l’IA : preuves verbales implicites** – Elles sont générées automatiquement lorsque l’enregistrement détecte, dans la piste audio de la vidéo, des mentions qui semblent indiquer des points à retenir pour un suivi. Les notes générées par l’IA doivent d’abord être validées par leur propriétaire (voir le tableau de bord de l’espace de travail ci-dessous). Une fois approuvées, elles s’apparentent aux notes de commande vocale : elles apparaissent sur la timeline et doivent être **positionnées et finalisées** par l’utilisateur. L’IA aide également à positionner la note en essayant d’identifier le ou les objetsmentionnés.

- **Panneau « Notes et résumé »** – Ouvre un panneau latéral affichant toutes les notes, les thèmes clés et un résumé exécutif de la ressource. Un clic sur un élément vous amène à ce moment précis de la vidéo.  

  ![Résumé exécutif d’un élément Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-exec-summary.png) *Résumé exécutif Avatour lors de la présentation d’un élément lors d’une réunion*

  ![Thèmes Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-topics.png) *Thèmes Avatour lors de la présentation d’un élément lors d’une réunion*

  Depuis le **panneau latéral**, vous pouvez **imprimer un rapport sur un actif** ou **le télécharger au format TXT ou CSV**. Les rapports peuvent inclure plusieurs éléments que vous pouvez **sélectionner avant l'exportation**. 

  ![Menus d'impression du rapport sur les actifs Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-print-menus.png)  
    *Menus d’impression / de téléchargement du rapport sur les ressources Avatour* 

 ![Sélection des éléments du rapport sur les ressources Avatour à imprimer](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-element-selection.png)  
    *Menu de sélection des éléments du rapport sur les ressources Avatour*

- **Partager le lien** – Partagez un lien vers une note ou une scène spécifique de la ressource.  
- **Sous-titres (CC)** – Affichez la transcription du texte à l’écran pendant la lecture de la vidéo.

##### Barre d’outils de la ressource (espace de travail)

Lors de la consultation d’une ressource dans un espace de travail, la barre d’outils est similaire mais optimisée pour une utilisation individuelle :

![Menu Avatour lors de la présentation d’un élément en dehors d’une réunion, par exemple lors de la consultation d’un espace de travail](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-workspace.png) *Menu Avatour lors de la présentation d’un élément dans un espace de travail*

- **Timeline vidéo / Barre de progression** – Affiche la progression de la vidéo avec des notes et les thèmes clés extraits de la piste audio. Cliquez n’importe où sur la timeline pour parcourir la vidéo. Cliquez sur une note ou un sujet pour accéder à ce moment et ouvrir la note. Comprend les commandes **Lecture / Pause**.  
- **Instantané, Notes, Panneau des notes et du résumé, Partager le lien, Sous-titres**  
- Non disponible : **Spotlight, POV** (ces fonctionnalités nécessitent la présence de participants en direct)  
- Commandes supplémentaires :
    - **Par pas de 10 secondes** – Avance/retour rapide 
 - **Vitesse de lecture** – Réglage de la vitesse (0,5×–2×) 
 - **Découper la vidéo** – Découper le début ou la fin de la vidéo


## 4. Pour les utilisateurs « Host » et « Admin » - Console Web Avatour {#for-host-and-admin-users-avatour-web-console}

Lorsque vous vous connectez à votre compte utilisateur Avatour, vous accédez à la **console Web**.  

### 4.1 Console Web - Présentation du menu principal {#web-console-overview-main-menu}

Sur le côté gauche, vous verrez les éléments de menu suivants :

![Console Web Avatour - Menu principal](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu.png) *Console Web Avatour - Menu principal*

- **Espaces de travail** – Organisez efficacement votre contenu. Chaque espace de travail contient des **Ressources**, des **Collaborateurs**, des **Réunions** et des **Paramètres**.  
- **Ressources** – Accédez à toutes vos ressources (vidéos, images, PDF) et gérez-les. Les administrateurs peuvent consulter toutes les ressources du compte, et les ressources partagées sont visibles par tous les utilisateurs.  
- **Profil** – Gérez votre langue, votre mot de passe et l’authentification à deux facteurs (2FA).  
- **Analyses** – Suivez l’activité des sessions, l’utilisation des espaces de travail et les indicateurs de retour sur investissement.  
- **Paramètres** *(administrateurs uniquement)* – Configurez les paramètres par défaut des espaces de travail, des réunions et des ressources à l’échelle de l’organisation. Les administrateurs peuvent également personnaliser l’identité visuelle (logo, couleurs, arrière-plans).  
- **Compte** *(administrateurs uniquement)* – Gérez les utilisateurs enregistrés et les caméras à 360°.  
- **Connexion de l’appareil** – Saisissez le code affiché sur votre caméra à 360° pour l’associer à votre compte. Voir également la section 5.3 « Compte » ci-dessous.
- **Tutoriels** – Accédez à des tutoriels guidés et au présent Guide de l’utilisateur et des bonnes pratiques 
- **Déconnexion** – Déconnectez-vous de la console.

> Les sections telles que Profil, Connexion de l’appareil, Tutoriels et Déconnexion sont intuitives et ne comportent pas de sous-sections détaillées.

---

### 4.2 Console Web – Détails par élément de menu (avec images) {#web-console-details-by-menu-item}

#### 4.2.1 Espaces de travail

Les espaces de travail sont des unités organisationnelles flexibles qui vous permettent de gérer les ressources, les collaborateurs et les réunions en un seul et même endroit. Vous pouvez créer un nouvel espace de travail à l’aide du bouton **Nouvel espace de travail** situé dans le coin supérieur droit.

![Console Web Avatour - Rubrique du menu principal « Espaces de travail »](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspaces.png) *Console Web Avatour - Rubrique du menu principal « Espaces de travail »*

Cliquez sur l'icône en forme de cloche pour afficher un récapitulatif de l'activité de l'espace de travail au cours des 7 derniers jours.

![Console Web Avatour - Activités récentes de l'espace de travail](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspace-recent-activities.png) *Activités récentes de l'espace de travail*

À l'intérieur d'un espace de travail :

![Espace de travail Avatour avec le panneau des ressources, le tableau de bord et le panneau des réunions](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-dashboard.png) *Espace de travail avec les ressources (à gauche), tableau de bord de l’espace de travail (au centre), réunions (à droite)*

Au centre, vous voyez le tableau de bord de l’espace de travail, qui vous offre une vue d’ensemble de toutes les notes contenues dans les ressources attribuées à cet espace de travail, avec plusieurs menus déroulants permettant de filtrer les notes selon divers attributs. Vous pouvez également y accepter ou supprimer les notes suggérées par l’IA. Il est également possible d’exporter toutes les notes depuis cette vue.

Dans les menus du bas, vous trouverez :

- **Ressources** – Gérez les fichiers attribués à cet espace de travail et ajoutez-en de nouveaux.  
- **Collaborateurs** – 
  Contrôlez l’accès aux espaces de travail par 
 - **Observateur** – Peut consulter les ressources. L’invitation crée un utilisateur « Invité » si nécessaire. 
 - **Éditeur** – Contrôle total de l’espace de travail, mêmes droits que l’Hôte. L’invitation fait passer l’utilisateur au statut d’Hôte si nécessaire.  
> Plusieurs utilisateurs peuvent accéder simultanément à un espace de travail sans avoir à organiser de réunion. Les espaces de travail publics et les paramètres d’accès aux réunions offrent d’autres possibilités d’accès.  
- **Rapport** – Générez un rapport à l’aide d’un modèle d’inspection sur les ressources sélectionnées de l’espace de travail. Les réponses sont générées par l’IA à partir de la ou des pistes audio des vidéos sélectionnées et peuvent être modifiées.  

![Rapport d’espace de travail Avatour et sélection des éléments](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-selection-and-workspace-report.png) *Rapport d’espace de travail et sélection des éléments*

- **Carte** – Affichez les emplacements des éléments équipés d’un GPS sur une carte, comme décrit ci-dessus pour les réunions. 
- **Réunions** – Organisez des réunions dans l’espace de travail à l’aide des options suivantes : 
 - **Démarrer une réunion** – Démarrez une réunion ad hoc. Le bouton affiche **Rejoindre la réunion** lorsqu'une réunion est déjà en cours.
    - **Copier le lien de la réunion** – Copiez le lien de la réunion dans votre presse-papiers interne et ajoutez-le là où vous le souhaitez (par exemple, dans une invitation via le système de calendrier de votre choix ou dans un e-mail).
    - **Inviter via un calendrier externe** – Utilisez les calendriers Microsoft Teams, Microsoft 365, Outlook, Google ou Apple pour envoyer vos invitations.
    - **Ajouter** – Générez une invitation avec Avatour. Cependant, les modifications apportées à l’événement du calendrier risquent de ne pas être correctement mises à jour. Il est préférable d’inviter les participants à l’aide des options ci-dessus : **Copier le lien de la réunion** et **Inviter via un calendrier externe**.
- **Paramètres** – Configurez les paramètres par défaut de l’espace de travail et des réunions :

![Paramètres Avatour - Vue de l’espace de travail](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-settings.png) *Paramètres de l’espace de travail*

**Paramètres de l'espace de travail**

- **Modèle de rapport** – Sélectionnez un modèle d'inspection pour les rapports générés par l'IA. Vous pouvez les importer depuis votre compte (voir ci-dessous).  
- **Activer les notifications** – E-mails récapitulatifs quotidiens concernant les modifications de statut des notes.  

![Notifications par e-mail - Exemple](https://res.cloudinary.com/avatour/image/upload/c_crop,h_600,w_600,x_170,y_60/avatour-screenshot-email-notification.png) *Exemple de notifications par e-mail*

- **Espace de travail public** – Toute personne disposant du lien peut consulter directement les ressources.

**Paramètres de réunion**
  
* **Authentification requise** – Les participants doivent se connecter.  
* **Autoriser l’accès en tant qu’invité** – Permet aux utilisateurs non enregistrés de consulter les ressources. 
* **Démarrage automatique de l’enregistrement / Démarrage manuel** – Choisissez si les réunions sont enregistrées automatiquement ou si l’enregistrement est lancé manuellement. 
* **Hôte requis** – L’hôte doit admettre les participants ; la réunion prend fin lorsque l’hôte quitte la session.
* **Autoriser l’accès en tant que spectateur** – Participer sans micro ni caméra ; communiquer via le chat. Lorsque cette option est activée, un lien de réunion pour les spectateurs s’affiche.
* **Réunions protégées par mot de passe** – Exiger un mot de passe pour participer.
* **Afficher la question sur les économies de déplacement** – Demandez aux participants si la réunion a permis de réduire les déplacements.

> Les paramètres peuvent être combinés (par exemple, aucun animateur requis mais protection par mot de passe).

---

#### 4.2.2 Ressources

Gérez toutes les vidéos à 360°/2D (MP4, MOV et Insta360 INSV), les images (PNG, JPEG / JPG, HEIC, GIF, BMP, TIFF et Insta360 INSP) et les PDF. Téléchargez ou transférez des ressources, affectez-les à des espaces de travail, partagez-les avec d’autres utilisateurs, renommez-les, imprimez ou téléchargez des rapports, activez le floutage des visages et la synthèse par IA. Les fichiers Insta360 sont assemblés automatiquement dans le cloud et peuvent également être transférés directement depuis l’Avatour Camera Control App (voir section 5.4.4).

![Console Web Avatour - Élément du menu principal « Ressources »](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets.png) *Élément du menu principal « Ressources »*

Vous pouvez également générer le code HTML permettant l’intégration publique d’un élément, par exemple sur votre site web. Il suffit de cocher la case « Activer l’intégration publique », puis de cliquer sur « Enregistrer » pour obtenir le code.

![Console Web Avatour - Élément du menu principal « Ressources »](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets-embed-code.png) *Élément du menu principal « Ressources »*

#### 4.2.3 Paramètres

Les utilisateurs administrateurs ont accès à ce menu pour gérer **centralement les paramètres de l’ensemble de la plateforme Avatour pour TOUS les espaces de travail. Les modifications apportées à ces paramètres s’appliqueront à partir du moment où elles sont effectuées (par exemple, aux espaces de travail nouvellement créés et non aux espaces de travail existants)**. Chaque paramètre peut être coché ou décoché pour devenir le paramètre par défaut sur l’ensemble de la plateforme. Chaque paramètre peut également être verrouillé, ce qui signifie que le paramètre par défaut ne peut pas être modifié par les autres utilisateurs de la plateforme. Nous proposons également des domaines personnalisés et une personnalisation de l’image de marque.

![Console Web Avatour - Élément du menu principal « Paramètres »](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-1-of-2?_v_2026-10-31.png)

![Console Web Avatour - Paramètres du menu principal](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-2-of-2.png) *Section Paramètres*

#### 4.2.4 Compte

Vous pouvez ici consulter les détails de votre compte et gérer les comptes d'utilisateurs enregistrés (Hôte, Admin, Invité), y compris leurs droits d'accès à l'espace de travail, ainsi que télécharger des modèles d'inspection pour générer des rapports sur l'espace de travail (voir ci-dessus).

![Console Web Avatour - Élément de menu principal « Compte »](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-1-of-3.png) *Aperçu du compte - Sections supérieures*

![Console Web Avatour - Rubrique du menu principal « Compte »](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-2-of-3.png) *Aperçu du compte - Gestion des accès à l'espace de travail*

![Console Web Avatour - Élément de menu principal « Compte »](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-3-of-3.png) *Aperçu du compte - Sections inférieures*

#### 4.2.5 Analyses

Fournit des informations sur les réunions, l'utilisation de l'espace de travail et les indicateurs de retour sur investissement.

![Console Web Avatour - Rubrique du menu principal « Analyses » (1 sur 3)](https://res.cloudinary.com/avatour/image/upload/v1794224327/avatour-screenshot-main-menu-analytics-1-of-3.png) *Analyses - Réunions en direct et engagement sur l'espace de travail*

![Console Web Avatour - Rubrique du menu principal « Analyses » (2 sur 3)](https://res.cloudinary.com/avatour/image/upload/v1794402103/avatour-screenshot-main-menu-analytics-2-of-3.png) *Activité de l'espace de travail et ressources consultées*

![Console Web Avatour - Rubrique « Analytics » du menu principal (3 sur 3)](https://res.cloudinary.com/avatour/image/upload/v1794384113/avatour-screenshot-main-menu-analytics-3-of-3.png) *Économies et utilisation des licences par appareil* 

## 5. Sur place - Comment utiliser le kit clé en main Avatour {#onsite-how-to-use-the-avatour-turnkey-kit}

### 5.1 Pour commencer
Vous trouverez ici un guide en ligne très complet pour vous aider à faire vos premiers pas avec le kit clé en main Avatour : [Guide de démarrage rapide – Kit clé en main Avatour 3.1 (configuration du Pilot PanoX V2)](https://avatour.com/quickstart-panox-v2)

Voici également l'image accompagnée d'instructions que vous trouverez à l'intérieur du couvercle de la mallette du kit 3.1.
![Image à l'intérieur du couvercle de la mallette du kit Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-turnkey-kit-3.1-inside-lid-picture.png) *Image à l'intérieur du couvercle de la mallette du kit Avatour* 

Suivez le guide et les instructions pour déballer, assembler et mettre en marche votre caméra.

---

### 5.2 Conseils utiles

#### Batterie externe – Des réunions en direct plus longues et une meilleure gestion thermique 

La batterie interne de la caméra a une autonomie de 30 à 45 minutes. Une alerte s’affiche lorsque la batterie est faible. Avec une batterie externe, vous pouvez prolonger l’autonomie, voire la rendre illimitée, car vous pouvez changer de batterie pendant l’utilisation.

- **Si votre kit comprend une batterie Ulanzi :** fixez-la entre la base du trépied et la perche télescopique, puis connectez la batterie à la caméra via USB-C.  

- **Si votre kit comprend une perche à batterie Telesin :** fixez la caméra directement sur la perche à batterie télescopique Telesin et connectez-la via USB-C.  

Utilisation de la batterie externe :

1. Prolonge l’autonomie totale de 30 à 45 minutes (batterie de la caméra uniquement) à 2 à 3 heures.  
2. Apporte davantage de stabilité à l’installation de la caméra.  
3. Contribue à prévenir tout risque de surchauffe.  

**Remarques importantes :** 
> Nous vous recommandons de toujours utiliser la batterie externe dès le début, en particulier pour les réunions en direct. 
> 
> Vous pouvez utiliser n’importe quelle batterie externe, mais les solutions mentionnées ci-dessus s’intègrent parfaitement à la caméra 360°. 
> 
> Vous pouvez également brancher la caméra 360° directement sur le secteur, mais cela limitera votre mobilité.

#### Considérations audio pour les réunions en direct et les enregistrements

- **Environnements bruyants :** 
  Utilisez le casque Shokz fourni dans votre kit pour une capture audio claire. 
 - **Mise en marche/arrêt :** Maintenez le bouton « + » enfoncé pendant 3 secondes (LED bleue = allumé, LED rouge = éteint).  
    - **Mode d'appairage Bluetooth :** lorsque le casque est éteint, maintenez le bouton « + » enfoncé pendant 5 secondes (la LED clignote en bleu/rouge). 
 - **Volume :** utilisez les boutons « + » et « - ».  

- **Environnements calmes / plusieurs participants à proximité de la caméra :** 
  Utilisez le haut-parleur à pince NoxGear. Il n'offre pas la même qualité audio que les haut-parleurs de conférence (par exemple, le Jabra Speak), mais il se fixe facilement à votre chemise et capte efficacement les voix à proximité. 
 - **Mise en marche/arrêt :** maintenez le bouton Lecture/Pause enfoncé pendant 2 secondes.  
    - **Mode d'appairage Bluetooth :** Passe automatiquement en mode d'appairage à la mise sous tension (la LED clignote en bleu/rouge ; elle reste allumée en bleu lorsque l'appairage est établi). 
 - **Volume :** Utilisez les boutons « + » et « - ».  

- **Utilisation de votre propre appareil :** si vous préférez utiliser un autre appareil (par exemple, un haut-parleur de conférence ou un casque personnel), vous pouvez le coupler via la caméra : Paramètres → Bluetooth.

**Remarques importantes :** 
> Lorsqu’un appareil audio est connecté avec succès, vous entendrez un message de confirmation et verrez s’afficher, dans la partie supérieure de l’écran de la caméra, l’icône d’un casque audio.
> 
> Restez bien à l’intérieur de la portée de la connexion Bluetooth, sinon vous risquez de perdre la connexion audio. 

#### Connectivité
**Avant de commencer :** Assurez-vous d’avoir une connexion Internet via :

- **Wi-Fi local** (recommandé)
- **Réseau mobile** (si vous êtes hors de portée du Wi-Fi)

**Débit recommandé :** 10 Mbps en débit montant/descendant pour un streaming à 360° complet (~5 Mbps). Un débit inférieur (1 à 2 Mbps) ne fonctionne que lorsque vous restez immobile.

##### Tester la vitesse du réseau
- **Test sur un seul site :** utilisez n’importe quel outil de mesure de vitesse que vous utilisez habituellement (par exemple, [Speedtest](https://www.speedtest.net)) pour vérifier à la fois la bande passante en envoi et en réception.   
- **Test en se déplaçant sur le site :** Depuis la caméra : Paramètres → Réseau → Test de connexion. Parcourez l’ensemble de l’espace pour vérifier la couverture et la bande passante.

##### Wi-Fi local
- Fortement recommandé pour des connexions stables.  
- Si le service informatique exige une liste blanche, retrouvez l’adresse MAC : Paramètres → À propos → Adresse Wi-Fi.

##### Réseau mobile
**Option A : point d’accès et carte SIM fournis avec le kit**  

- Fixez le point d’accès GlocalMe à la batterie Telesin (aimant).  
- Cela garantit l’absence d’interférences et maintient la connexion si vous vous éloignez de la caméra.  
- Dépannage :
    - Vérifiez que la carte SIM préinstallée est bien présente (et non une carte SIM Cloud). 
 - Activez la 5G dans le gestionnaire de cartes SIM.  
    - Vérifiez que l’APN est correct pour votre région ([Guide de configuration de l’APN](https://avatour.com/support/how-do-i-change-the-apn-on-my-glocalme-hotspot)).

**Option B : Point d’accès personnel / carte SIM**
- Utilisez votre propre smartphone ou un point d’accès dédié.  

**Remarques importantes :**  
> Laissez le point d’accès désactivé lorsque vous êtes connecté au Wi-Fi ; n’activez-le que lorsque vous êtes hors de portée. Le système d’exploitation de la caméra bascule dynamiquement entre les réseaux Wi-Fi en fonction de la puissance du signal et peut passer par inadvertance au point d’accès même lorsqu’une connexion Wi-Fi est disponible.

> Veillez à ce que le point d’accès soit toujours en ligne directe  avec la caméra à 360°, par exemple, ne le placez pas dans la poche arrière de votre pantalon, car votre corps ferait obstacle.

> Les réseaux mobiles peuvent limiter la bande passante de manière inattendue. Vérifiez auprès de votre opérateur les limites de votre forfait de données, ou contactez l’assistance Avatour si vous utilisez notre point d’accès et notre carte SIM.
 
> Dans certains cas, les réseaux 4G / LTE peuvent offrir un meilleur signal que les réseaux 5G. Testez toujours les deux.

##### Situations de faible bande passante
- Enregistrez à l’avance des vidéos du lieu pour les visionner plus tard ([guide d’enregistrement](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).  
- Partagez le flux vidéo de la caméra d’un smartphone pour pallier les zones à faible bande passante (0,1 à 0,3 Mbps en envoi).

##### Absence de connexion
- Seules les vidéos préenregistrées peuvent être utilisées ([guide d’enregistrement](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).

#### Autres participants sur place – Bonnes pratiques

Lorsque plusieurs participants rejoignent une réunion Avatour en direct depuis le même lieu que la caméra à 360°, une gestion rigoureuse de l’**audio et de la bande passante** est essentielle :  

- Chaque smartphone, tablette ou ordinateur portable connecté sur place consomme de la bande passante et peut nuire à la qualité du flux vidéo de la caméra à 360°.  
- La présence de plusieurs microphones et haut-parleurs dans un même espace peut provoquer un **retour audio**, rendant l’expérience de la réunion désagréable pour tous les participants.

Pour remédier à ces problèmes, suivez ces **bonnes pratiques** :

- **Utilisez des écouteurs filaires ou sans fil :** de préférence avec une fonction de réduction du bruit pour éviter l’écho et le larsen.  
- **Mode « Sur place » :** rejoignez la réunion en mode « Sur place » lorsque vous êtes physiquement présent à proximité de la caméra à 360°, car ce mode est optimisé pour une utilisation sur site :
    - Il coupe par défaut le micro et le haut-parleur du participant.
    - Il **ne** transmet **pas** le flux vidéo de la caméra du participant.
    - Il **ne** affiche **pas** le flux de la caméra à 360° dans le navigateur du participant.
    - Économise la bande passante du réseau, garantissant ainsi à la caméra à 360° un débit de transmission maximal pour la diffusion en direct.
    - Utile lorsqu’un utilisateur souhaite partager des détails spécifiques ; vous **pouvez partager à votre tour le flux de votre caméra** pour offrir des vues ciblées.
- **Couper le son lorsque vous ne parlez pas activement :** évite les larsens indésirables et les distractions.
- **Utilisez un réseau distinct si possible :** connectez votre smartphone à un réseau différent de celui de la caméra afin de réduire les interférences.

Le respect de ces consignes garantit une visite en direct fluide et de haute qualité, tant pour les participants sur place que pour ceux à distance.

### 5.3 Application Avatour 360° Camera App {#avatour-360-camera-app}

L’application Avatour 360° Camera App fonctionne directement sur la Pano X V2. Vous pouvez également contrôler la caméra depuis votre téléphone à l’aide de l’application Avatour Camera Control App (voir la section 5.4.2), mais les téléchargements s’effectuent toujours ici, dans la Galerie de la caméra.

Voici (1) le menu principal, (2) les paramètres et (3) les paramètres réseau.

![Avatour 360° Camera App - Les trois menus](https://res.cloudinary.com/avatour/image/upload/v1795447938/avatour-screenshot-cam-app-3-menu-screens.png) *Avatour 360° Camera App - 3 menus*

**Capture rapide** - Pour enregistrer facilement des vidéos à 360° hors ligne sur la carte mémoire SD de la caméra 360°. - Pour une description détaillée, consultez [Comment enregistrer et mettre en ligne des vidéos à 360° avec l'application Avatour ?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app). Nous vous recommandons d’utiliser un périphérique audio externe (connecté via Bluetooth). N.B. : Vous pouvez également modifier l’angle de prise de vue de 360° à 270°, 180° ainsi qu’en vidéos et photos 2D standard, par exemple pour mettre l’accent sur certains éléments ou masquer des zones confidentielles. Il suffit de changer de mode dans le coin inférieur droit une fois sur l’écran de capture rapide (*ceci n’est toutefois possible que si une résolution 4K est sélectionnée dans les paramètres de capture rapide – voir ci-dessous*)

**Réunion en direct** – Pour les visioconférences en direct à 360°. Vous verrez vos espaces de travail et, en cliquant sur l’un d’entre eux, vous lancerez le flux vidéo en direct depuis la caméra à 360°. Avant de pouvoir rejoindre la réunion avec votre caméra à 360°, vous devez connecter un périphérique audio via Bluetooth. Pour une description détaillée, consultez [Comment démarrer une réunion Live Capture avec votre caméra Pilot ?](https://avatour.com/support/comment-lancer-une-réunion-Live-Capture-avec-votre-caméra-Pilot)

Lorsque vous organisez une réunion Live Capture avec votre caméra à 360°, vous disposez d’outils de réunion similaires à ceux disponibles lorsque vous participez à la réunion via un navigateur. Voici un aperçu des différents écrans auxquels vous aurez accès pendant une réunion en direct. Il vous suffit de balayer l’écran vers le côté pour changer de vue.

![Avatour 360° Camera App - Trois menus](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-screens.png) *Application Avatour 360° Camera App - 5 écrans pendant une réunion en direct*

Lorsque vous appuyez sur l'écran, vous accédez à certains paramètres, dont la plupart ont déjà été décrits ci-dessus. Voici un autre aperçu.

![Avatour 360° Camera App - Paramètres pendant les réunions en direct](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-settings-screens.png) *Avatour 360° Camera App - Paramètres pendant les réunions en direct*

L’option « Optimiser le mouvement » est principalement destinée aux spectateurs utilisant des casques de réalité virtuelle afin de réduire le risque potentiel de mal des transports et de tremblements visuels. Le verrouillage de la direction et la modification de l’angle de prise de vue sont décrits ci-dessus.

**Galerie** – Retrouvez ici toutes vos vidéos et photos à 360° prêtes à être téléchargées vers la console Web Avatour – aucune étape manuelle supplémentaire, telle que l’assemblage ou la conversion de format de fichier, n’est nécessaire. Vous pouvez importer et supprimer des ressources en masse : appuyez sur « Sélectionner » en haut de l’écran. Avant l’importation, vous pouvez choisir plusieurs étapes de traitement telles que « Flouter les visages », générer un « résumé IA » et optimiser le signal audio avec « Améliorer la parole ». Vous pouvez même choisir un espace de travail auquel attribuer le fichier — celui-ci figurera bien sûr également dans la section générale des fichiers de la console Web.

**Paramètres** — Dans les paramètres, vous disposez des options suivantes :

- **Réseau** : cette option vous permet de modifier le réseau Wi-Fi auquel la caméra est connectée ou d’effectuer un test de connexion réseau pour vérifier votre débit de streaming
- **Audio Bluetooth** : Connectez ici tout périphérique audio Bluetooth pour les réunions en direct (obligatoire) et la capture rapide (fortement recommandé). Le microphone et le haut-parleur intégrés à la caméra ne sont pas très puissants.
- **Capture en direct** : réglez vos paramètres de capture en direct en fonction de la bande passante disponible, de la sensibilité VR de l’invité ou de la présence ou non des lentilles de protection sur votre caméra :

    - **Fréquence d’images cible (facultatif)** : réglez la fréquence d’images de votre vidéo de capture en direct entre 15 ips, 24 ips et 30 ips. Des fréquences d’images plus élevées produisent une vidéo plus fluide, mais nécessitent davantage de bande passante en upload. Par défaut : 15 ips
    - **Débit binaire cible** : vous permet d’augmenter ou de réduire le débit binaire maximal de diffusion en continu pour votre « Live Capture ». Vous pouvez définir votre débit binaire cible entre 1 Mbps et 10 Mbps. Des débits binaires plus élevés se traduisent par une meilleure résolution vidéo, mais nécessitent davantage de bande passante en upload. Par défaut : 5 Mbps
    - **Optimiser le mouvement** : cette option réduit la fréquence d’images de la vidéo, ce qui allège la charge sur la bande passante de téléchargement de votre réseau et augmente votre débit de diffusion. De plus, cette option contribue à réduire le mal des transports chez les participants en réalité virtuelle. Par défaut : Désactivé
    - **Verrouillage de la direction** : cette option « verrouille » la vue à 360°, quel que soit le mouvement que vous effectuez avec la caméra 360°. Si vous souhaitez que la vidéo à 360° suive les mouvements de la caméra, par exemple pour « pointer » l’objectif avant vers un objet, réglez le verrouillage de direction sur Non. La caméra se comportera alors comme une caméra traditionnelle, ce qui peut s’avérer plus utile pour les visites guidées. Par défaut : Oui
    - **Orientation initiale** : Lorsque vous réglez le verrouillage de direction sur « Non », vous pouvez choisir quelle caméra (avant ou arrière) doit servir d’orientation initiale au démarrage de la vidéo en direct. Par défaut : orientée vers l’opérateur, car c’est la manière la plus naturelle de démarrer une réunion en direct (= caméra arrière). La capture rapide fonctionne différemment (la caméra avant est l’orientation initiale par défaut – voir ci-dessous).

- **Capture rapide** : ajustez vos paramètres de « Capture rapide » en fonction de la fréquence d’images vidéo souhaitée, de la bande passante disponible pour le téléchargement des vidéos enregistrées et d’autres préférences. Les fonctionnalités liées à la carte, telles qu’expliquées ci-dessus (par exemple, vue cartographique, notes sur une carte) sont disponibles lorsqu’un signal GPS est reçu et que le paramètre de localisation dans les réglages natifs de l’appareil photo est activé (ce qui devrait être le cas par défaut). L’icône de localisation / GPS dans le coin supérieur droit de l’écran « Capture rapide » doit être verte. La réception du signal GPS et l’établissement de la connexion peuvent prendre quelques instants.
    - **Résolution** : vous pouvez modifier la résolution ici. *(Les résolutions 6k sont expérimentales et nécessitent une étape d’assemblage manuel dans la Galerie avant le téléchargement vers la console Web Avatour.)*
 - **4k** - Il s’agit de la résolution standard, qui offre un bon compromis entre qualité vidéo et taille de fichier.
 - **6k à 30 images par seconde** *(nécessite une étape supplémentaire d’assemblage dans la Galerie)*
 - **6k à 10 images par seconde** *(nécessite une étape supplémentaire d’assemblage dans la Galerie)* - Cette option est utile si vous souhaitez réduire la taille du fichier par rapport à celle obtenue avec 30 images par seconde, lorsque la fluidité du mouvement est moins importante.
 - Pour d’autres résolutions, vous pouvez également utiliser les applications natives de l’appareil photo, y compris sur le PanoX V2. Pour plus de détails, consultez [Comment enregistrer et mettre en ligne des vidéos à 360° avec l’application Avatour ?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)
    - **Fréquence d’images cible** *(disponible uniquement pour la résolution 4K)* - Réglez la fréquence d’images de vos enregistrements vidéo en mode « Quick Capture » entre 15 ip, 24 ip et 30 ip. Des fréquences d’images plus élevées produisent une vidéo plus fluide, mais augmentent la taille du fichier vidéo et le temps de mise en ligne. Recommandé : 30 images par seconde
    - **Débit binaire cible** *(disponible uniquement pour la résolution 4K)* Définissez le débit binaire cible pour les téléchargements Quick Capture entre 5 Mbps et 20 Mbps. Des débits binaires plus faibles augmentent la vitesse de téléchargement, mais réduisent la qualité vidéo. Recommandé : 20 Mbps
    - **Verrouillage de l’orientation** : identique à ce qui précède pour la capture en direct. L’orientation initiale par défaut est toujours l’objectif avant pour la capture rapide.

  > Consultez également notre [calculateur de taille de fichier vidéo Avatour 360°](https://avatour.com/support/avatour-360deg-video-file-size-calculator) pour plus de conseils sur les paramètres ci-dessus et la taille des fichiers vidéo. Pour éviter d’épuiser votre espace de stockage, une alerte s’affichera afin que vous puissiez arrêter l’enregistrement et libérer de l’espace (par exemple en transférant des vidéos de la Galerie vers les ressources de la console Web Avatour).

- **Tutoriel** : accédez au petit tutoriel destiné aux opérateurs de caméra.

- **Démarrage / Écran d’accueil** : ici, vous pouvez définir Avatour comme écran d’accueil par défaut lorsque vous allumez la caméra. (N.B. : veuillez choisir uniquement Avatour ou Launcher2 parmi les options affichées).

![Avatour 360° Camera App - Connexion au compte](https://res.cloudinary.com/avatour/image/upload/v1795508708/avatour-screenshot-cam-app-3-startup-screens) *Avatour 360° Camera App - Démarrage / Sélection de l'écran d'accueil*

- **À propos** : affichez le numéro de série de l'appareil et la version du logiciel. Vous pouvez également vérifier ici si des mises à jour logicielles sont disponibles. Si une mise à jour logicielle est proposée, veuillez l'autoriser dans les paramètres.

**Compte / Connexion** - Pour vous connecter avec votre compte hôte ou administrateur Avatour. Lorsque vous êtes déconnecté, les options de menu « Live Meeting » et « Connexion » sont grises. Cliquez sur « Connexion » pour afficher le code à 6 chiffres, puis rendez-vous dans la section « Appareil » de la console Web sur votre ordinateur portable et saisissez-y le code (voir également ci-dessus « Connexion à l’appareil » au point 4.1). Vous pouvez également scanner le code-barres avec votre smartphone, ce qui vous redirigera vers la section « Appareil » de l’application sur votre smartphone, où vous pourrez alors saisir le code à 6 chiffres (vous devez pour cela être connecté sur votre smartphone).

![Avatour 360° Camera App - Connexion au compte](https://res.cloudinary.com/avatour/image/upload/v1795448535/avatour-screenshot-cam-app-3-login-screens) *Avatour 360° Camera App - Connexion au compte*

**Mains libres** - Vous pouvez ici connecter votre smartphone via Bluetooth à la caméra 360° pour effectuer des prises de vue rapides et démarrer/arrêter une réunion en direct depuis votre smartphone. Actuellement, nous ne prenons en charge que Chrome sur les téléphones Android pour la page de connexion (Avatour.live/remote...). Saisissez le code PIN de couplage sur votre smartphone, puis cliquez sur « Se connecter ». Suivez les instructions affichées sur votre téléphone pour coupler la caméra. 

![Avatour 360° Camera App - Connexion au compte](https://res.cloudinary.com/avatour/image/upload/v1795452577/avatour-screenshot-cam-app-1-plus-3-handsfree-screens.png) *Avatour 360° Camera App - Écrans mains libres sur la caméra et le smartphone*

Une fois la caméra à 360° appairée avec succès à votre smartphone, vous verrez s’afficher les deux écrans ci-dessus à droite sur votre smartphone ; ils vous permettent d’utiliser la fonction « Capture rapide » et de démarrer / arrêter une réunion en direct depuis votre smartphone.

Cela concerne les cas d’utilisation dans lesquels, parpar exemple, vous souhaitez commander la caméra à 360° à distance lorsqu’elle est fixée sur un casque. Pour les différentes options de fixation, consultez également [Quelles sont les différentes options de fixation pour la caméra à 360° ?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)

> **Astuce :** Vous pouvez également utiliser l’Avatour Camera Control App sur iOS et Android comme télécommande pour la Pano X V2 (voir section 5.4.2).

### 5.4 Application Avatour Camera Control (iOS et Android) {#avatour-camera-control-app}
 
L’application Avatour Camera Control connecte votre téléphone ou votre tablette à une caméra à 360°. Les fonctionnalités disponibles dépendent de la caméra :
 
|  | Pano X V2 | Insta360 X4, X4 Air, X5, X6 |
| --- | --- | --- |
| Fonction de l’application | Télécommande (mains libres) | Capture rapide et mise en ligne |
| Capture rapide | Démarrer et arrêter les enregistrements vidéo | Photos et vidéos |
| Réunions en direct | Démarrer et terminer des réunions en direct | Non disponible |
| Téléversement vers Avatour | Depuis la **Galerie** de l’Avatour 360° Camera App sur la caméra elle-même (voir section 5.3) | Depuis l’Avatour Camera Control App (voir section 5.4.4) |
| Connexion à votre téléphone | Bluetooth | Bluetooth pour détecter la caméra, puis via le Wi-Fi de la caméra |

#### 5.4.1 Mise en route {#camera-control-app-getting-started}
 
**Vous avez besoin :**
 
- D’un compte Avatour
- D’un téléphone ou d’une tablette sur lequel l’Avatour Camera Control App est installée
- D’une caméra 360° prise en charge : Pano X V2, ou Insta360 X4, X4 Air, X5 ou X6
 
**Connexion :**
 
1. Ouvrez l'application et saisissez votre adresse e-mail et votre mot de passe Avatour.
2. Si l'authentification à deux facteurs (2FA) est requise, saisissez le code à 6 chiffres fourni par votre application d'authentification.
 
**L'écran d'accueil comporte trois vignettes :**
 
- **Caméra :** contrôlez une Pano X V2 à distance ou connectez une Insta360 pour une capture rapide. La vignette indique si une caméra est connectée.
- **Galerie :** affichez, renommez, téléchargez et supprimez des fichiers depuis votre Insta360 ou votre téléphone (voir section 5.4.4).
- **Compte :** consultez votre nom, votre e-mail, votre entreprise, votre niveau d’abonnement et la version de l’application, ou déconnectez-vous.
 
![Avatour Camera Control App – Écran d’accueil, sélection de l’appareil photo, Galerie et Compte](https://res.cloudinary.com/avatour/image/upload/v1798818759/avatour-screenshot-mobile-app-home-camera-gallery-and-account-screens_cydlnn.png) *De gauche à droite : l'écran d'accueil, l'écran de sélection de la caméra, la Galerie et l'écran Compte*

#### 5.4.2 Pano X V2 : Télécommande pour une capture rapide et des réunions en direct {#camera-control-app-pano-x-v2}
 
Avec un Pano X V2, votre téléphone fait office de télécommande pour la caméra – par exemple lorsque celle-ci est fixée sur un casque ou un support (voir [Quelles sont les différentes options de fixation pour la caméra à 360° ?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)). Vous pouvez démarrer et arrêter les enregistrements vidéo en « Capture rapide », ainsi que démarrer et terminer des réunions en direct. La prise de photos depuis l’application sera disponible dans une version ultérieure.
 
> **Important :** vos enregistrements restent sur la caméra. Téléchargez-les depuis la **Galerie** de l’Avatour 360° Camera App directement sur la caméra (voir section 5.3).
 
**Connecter la Pano X V2**

L’application se connecte au Pano X V2 via Bluetooth. Activez le Bluetooth sur votre téléphone et restez à quelques mètres de la caméra.

1. Allumez la caméra.
2. Dans l’application, appuyez sur **Caméra**, puis sur **Pano X V2**.
3. Appuyez sur **Scanner le code QR** et scannez le code QR affiché sur l’appareil photo, ou saisissez le code PIN à 6 chiffres puis appuyez sur **Se connecter**.
 
Une fiche d’informations s’affiche brièvement lorsque l’appareil photo se connecte. Elle indique le nom et l’identifiant de l’appareil, le niveau de batterie et le périphérique audio connecté. Pour afficher à nouveau cette fiche, appuyez sur l’icône de l’appareil photo. Pour mettre fin à la connexion, appuyez sur **Déconnecter** sur la fiche.
 
**Enregistrement (Capture rapide)**
 
1. Appuyez sur **CAPTURE**.
2. Choisissez un mode d’objectif : **360**, **270**, **180** ou **2D**. Les modes plus restreints vous permettent de vous concentrer sur une zone précise ou d’exclure des zones confidentielles du cadre. Ils ne fonctionnent que si la résolution de la capture rapide de la caméra est réglée sur **4k** (voir section 5.3).
3. Appuyez sur le bouton d’enregistrement. Un compte à rebours indique depuis combien de temps vous enregistrez. Pour activer ou désactiver le microphone du casque, appuyez sur l’icône Bluetooth.
4. Pour arrêter l’enregistrement, appuyez à nouveau sur le bouton. Le message **Fichier enregistré dans la galerie** confirme que l’enregistrement a été sauvegardé dans la galerie de l’appareil photo.
 
![Avatour Camera Control App - Appairage du Pano X V2 et « Quick Capture »](https://res.cloudinary.com/avatour/image/upload/v1798818779/avatour-screenshot-mobile-app-pano-x-v2-pairing-and-quick-capture_z9ipx0.png) *De gauche à droite : appairage du Pano X V2, la fiche détaillée une fois la connexion établie, sélection du mode objectif et enregistrement en cours*
 
**Organiser une réunion en direct**

Avant de commencer, assurez-vous que :

- la caméra est connectée à votre compte Avatour (voir section 5.3, Compte / Connexion)
- un casque ou un haut-parleur Bluetooth est connecté à la caméra (voir section 5.2, Considérations audio)
- vous disposez du code de réunion de l'espace de travail vers lequel vous souhaitez diffuser
 
1. Appuyez sur **LIVE**.
2. Saisissez le code de réunion à 5 caractères de l’espace de travail vers lequel vous souhaitez diffuser. Vous le trouverez dans le lien de la réunion (`https://avatour.live/join?s=xxxxx`) ou sous **Informations sur la réunion** dans la réunion (voir section 3.2.4).
3. Appuyez sur **Démarrer la réunion**. Pendant la réunion, l’application affiche **Réunion en direct** et le nom de l’espace de travail.
4. Pour mettre fin à la réunion, appuyez sur **Terminer la réunion**. Le message **Réunion en direct terminée** confirme que la réunion est terminée.
 
![Avatour Camera Control App - Réunion en direct Pano X V2](https://res.cloudinary.com/avatour/image/upload/v1798818799/avatour-screenshot-mobile-app-pano-x-v2-live-meeting_fza7z8.png) *De gauche à droite : le champ du code de réunion, un code de réunion saisi et prêt à démarrer, une réunion en direct en cours, et la réunion terminée*

> **Remarque :** si une réunion ne peut pas démarrer, l’application affiche un message expliquant pourquoi.

#### 5.4.3 Insta360 : Capture rapide {#camera-control-app-insta360-quick-capture}
 
Avec une Insta360, vous enregistrez des photos et des vidéos à 360° à l’aide de l’application, puis vous les téléchargez sur Avatour (voir la section 5.4.4). Les réunions en direct ne sont pas disponibles avec les caméras Insta360 dans l’application.
 
**Avant de commencer**
 
> **Réglages de la caméra :** Dans l’application Insta360 ou sur la caméra, sélectionnez un mode vidéo 4K, 5,7K, 5,7K+ ou supérieur. N’utilisez pas les modes en boucle, qui divisent une capture en plusieurs segments.
 
- Chargez la caméra et vérifiez qu’une carte mémoire est insérée.
- Nous recommandons d’utiliser un microphone externe, en particulier si vous souhaitez utiliser la **synthèse par IA**. Un son clair donne de meilleurs résultats (voir section 6.5).
 
**Connectez l’Insta360**

L’application détecte l’Insta360 via Bluetooth, puis se connecte au réseau Wi-Fi propre à la caméra. Activez le Bluetooth et le Wi-Fi sur votre téléphone. Tant que votre téléphone est connecté au réseau Wi-Fi de la caméra, il ne dispose d’aucune connexion Internet : l’application vous demandera de changer de réseau lors du téléchargement (voir section 5.4.4).
 
1. Allumez la caméra et placez-la à proximité de votre téléphone.
2. Dans l’application, appuyez sur **Caméra**, puis sur **Insta360**.
3. Patientez pendant que l’application active le Wi-Fi de la caméra et s’y connecte. Vous n’avez pas besoin de modifier vous-même les paramètres Wi-Fi.
 
Une fiche d’informations s’affiche brièvement lorsque la caméra se connecte. Elle indique l’état de la batterie et de la charge, l’espace disponible sur la carte SD, le modèle, le numéro de série et la version du micrologiciel – vérifiez-la avant de lancer un enregistrement de longue durée. Pour afficher à nouveau cette fiche, appuyez sur l’icône de la caméra sur l’écran de capture. Pour mettre fin à la connexion, appuyez sur **Déconnecter** sur la fiche.
 
**Prendre des photos et enregistrer des vidéos**
 
1. Faites glisser l’aperçu en direct avec votre doigt pour explorer l’environnement à 360°.
2. Choisissez **PHOTO** ou **VIDÉO**.
3. Appuyez sur le bouton de l’obturateur. Pour la vidéo, un compteur indique depuis combien de temps vous enregistrez.
4. Pour arrêter l’enregistrement d’une vidéo, appuyez à nouveau sur le bouton.
 
Une confirmation s'affiche après chaque photo.
 
![Avatour Camera Control App - Insta360 Quick Capture](https://res.cloudinary.com/avatour/image/upload/v1798818740/avatour-screenshot-mobile-app-insta360-quick-capture_tgkbkk.png) *De gauche à droite : connexion au réseau de la caméra, la fiche détaillée une fois connecté, l'aperçu en direct et un enregistrement en cours*
 
> **Remarque :** les enregistrements Insta360 sont actuellement toujours en 360° complet. Les angles de vue plus étroits (270°, 180° ou 2D), comme sur la Pano X V2, ne sont pas encore disponibles pour les caméras Insta360.
 
> **Astuce :** l’application vous avertit lorsque la carte SD de la caméra est pleine à au moins 75 %. Téléversez vos fichiers et supprimez ceux dont vous n’avez plus besoin avant de continuer.

#### 5.4.4 Insta360 : Galerie et transfert {#camera-control-app-insta360-gallery-and-upload}
 
Lorsqu’une Insta360 est connectée, la **Galerie** affiche les fichiers présents sur la carte SD de la caméra. Vous pouvez également transférer des photos et des vidéos depuis la galerie de votre téléphone : appuyez sur **Inclure les photos et vidéos de cet appareil**, puis sélectionnez-les et transférez-les de la même manière.
 
- **Fichier unique :** appuyez dessus, puis choisissez **Importer** ou **Supprimer**, ou appuyez sur l’icône en forme de crayon pour le renommer.
- **Plusieurs fichiers :** appuyez sur **Sélectionner**, choisissez les fichiers, puis appuyez sur l’icône d’importation ou de suppression.
- **Actualiser la liste :** faites glisser vers le bas.
 
> **Remarque :** le renommage définit le titre de la ressource dans Avatour. Le nom de fichier d’origine reste inchangé.
 
> **Important :** **Supprimer** supprime le fichier de l’Insta360 ou du téléphone que vous consultez. Assurez-vous d’abord que le fichier a bien été importé.
 
**Après avoir appuyé sur « Télécharger » :**
 
1. Choisissez vos options de traitement. Les paramètres de votre organisation déterminent celles qui s’affichent.
    - **Floutage des visages** masque les visages.
    - **Améliorer la parole** rend les voix de la vidéo plus claires.
    - **Résumé par IA** crée un résumé et identifie les thèmes clés à partir de l’audio de la vidéo.
2. Appuyez sur **Suivant**, puis ajoutez les fichiers à n’importe quel espace de travail dont vous êtes propriétaire ou que vous pouvez modifier, ou ignorez cette étape.
3. Appuyez sur **Importer**. Si l’application vous demande de changer de réseau, connectez-vous à un réseau Wi-Fi capable d’accéder à Avatour, ou utilisez vos données mobiles.
4. L’application copie chaque fichier de l’appareil photo vers votre téléphone, puis l’importe. Laissez l’application ouverte jusqu’à ce qu’une coche apparaisse sur chaque fichier.
 
![Avatour Camera Control App – Galerie Insta360 et téléchargement](https://res.cloudinary.com/avatour/image/upload/v1798818819/avatour-screenshot-mobile-app-insta360-gallery-and-upload_k9dghf.png) *De gauche à droite : sélection des fichiers dans la galerie, options de traitement, ajout des fichiers aux espaces de travail et copie d’un fichier depuis la caméra avant son transfert*
 
> **Remarque :** une fois le téléchargement terminé, la copie présente sur votre téléphone est automatiquement supprimée. L’original reste sur la carte SD de l’Insta360 jusqu’à ce que vous le supprimiez.
 
> **Important :** les fichiers à 360° peuvent être très volumineux ; veillez donc à utiliser une bonne connexion Wi-Fi. Un téléchargement via LTE ou 5G peut épuiser votre forfait de données mobiles.
 
> **Remarque :** les fichiers Insta360 (.insv et .insp) sont assemblés dans le cloud et exportés à la résolution la plus élevée. Vous pouvez ensuite les retrouver sous **Ressources** dans la console Web (voir section 4.2.2).

## 6. Conseils sur les meilleures pratiques {#best-practice-advice}

### 6.1 Premières utilisations (informelles) et prise en main

Pour vos premières utilisations et pour vous familiariser avec la console Web Avatour et le kit clé en main Avatour, nous vous recommandons de suivre les étapes suivantes :

1. Emportez le kit chez vous et testez-le avec votre famille et vos amis en utilisant votre connexion Internet domestique.
2. Apportez le kit au bureau et connectez-vous au réseau de l’entreprise (des problèmes spécifiques à l’entreprise peuvent survenir, par exemple liés aux pare-feu d’entreprise, mais vous savez déjà, grâce à la première étape, qu’Avatour fonctionne et qu’il s’agit là d’un sujet que votre équipe informatique devra régler avec l’aide d’Avatour).
3. Commencez à utiliser Avatour sur place (en dehors de vos bureaux), sur le lieu de réunion où les participants à distance devraient normalement se rendre. D’autres problèmes de connectivité pourraient survenir ; Avatour vous aidera en collaboration avec votre équipe informatique.
4. Commencez à utiliser la solution avec des participants à distance, tant internes qu’externes.

### 6.2 Avant une réunion en direct avec vidéo à 360°

- Nous vous recommandons de réaliser une visite vidéo à 360° enregistrée avant toute visite en direct si le temps le permet, et ce pour trois raisons : (1) Disposer d’une solution de secours pour la visite en direct, (2) disposer d’un support de documentation et de révision ultérieure (en plus de la visite en direct enregistrée) et (3) commencer à créer une bibliothèque de vidéos à 360° de tous vos sites, ce qui peut s’avérer utile dans de nombreux cas de figure. 
- Chargez tous les composants du kit pendant au moins 90 minutes avant la réunion en direct. Nous vous recommandons de laisser tous les appareils en charge continue lorsqu’ils ne sont pas utilisés. Ainsi, tous les appareils seront toujours prêts, même pour des réunions imprévues et ponctuelles.
- Assurez-vous que le kit est entièrement assemblé (1. socle de trépied + 2. batterie Ulanzi / perche télescopique Telesin + 3. caméra à 360°).
- Vérifiez qu’un espace de travail a bien été créé pour accueillir une réunion en direct et incluez-y tous les éléments pertinents.
- Invitez tous les participants à la réunion via votre espace de travail. Cela génère une invitation sur les agendas de tous les participants et inclut le lien d’invitation à la réunion.
- Appairez et connectez à la caméra le casque ou l’enceinte Bluetooth que vous prévoyez d’utiliser pour votre visite guidée.
- Tous les utilisateurs de smartphones présents sur place doivent se connecter à un réseau différent de celui de la caméra. Cela permettra de réduire la charge sur la bande passante du réseau de la caméra.
- Si vous êtes seul en tant qu’opérateur caméra, emportez un smartphone avec vous au cas où vous souhaiteriez partager l’écran de votre smartphone pour montrer des détails précis.
- Vérifiez que la caméra à 360° peut se connecter à votre réseau Wi-Fi local.
- Avant une réunion Avatour, planifiez l’itinéraire que vous emprunterez dans les locaux. Effectuez une réunion Avatour test avec la caméra et vérifiez que toutes les zones disposent d’un débit supérieur à 1 Mbps. Vous pouvez consulter cette information directement sur l’écran de la caméra ou, en tant que participant à distance, en vous rendant dans les Paramètres et en activant l’option « Afficher le débit ».
- Si vous constatez que certaines zones disposent d’une bande passante faible, voire inexistante, il est préférable de prendre des photos ou d’effectuer un enregistrement. Ceux-ci pourront ensuite être présentés pendant la réunion afin que les participants à distance puissent les examiner. Vous pouvez suivre le guide ci-dessus qui explique notre fonctionnalité « Quick Capture » pour l’enregistrement hors ligne et le téléchargement de vidéos/images.
- Si des participants à distance qui n’ont jamais utilisé Avatour auparavant se joignent à la réunion, fournissez-leur un bref résumé de la plateforme, de ses fonctionnalités (vidéo 360° en direct, ressources, instantanés, annotations, mise en avant) et des outils de réunion.
- Vous pouvez commencer dans une autre solution de visioconférence (par exemple Teams, Zoom, Google Meet), mais avant de basculer vers Avatour, fermez complètement l’autre application de visioconférence. Dans certains cas, ces autres applications donneront la priorité au microphone, aux haut-parleurs ou à la webcam de votre appareil, ce qui les désactivera pour Avatour. De plus, n’utilisez PAS Avatour ET une autre solution de visioconférence en même temps, car cela réduirait la bande passante disponible.
- Si vous prévoyez d’utiliser la caméra à 360° dans un environnement à haute température, il est recommandé d’utiliser le module de refroidissement (Pilot Pano uniquement). Cela permettra de réduire les risques de surchauffe de la caméra et de son arrêt automatique.

### 6.3 Utilisation de la caméra sur site pour une réunion vidéo en direct à 360°

- Lorsque vous utilisez la caméra, veillez à **marcher lentement** et à **vous arrêter fréquemment pour poser la caméra sur son trépied**. Cela permet (1) d’améliorer la qualité vidéo, car vous générez moins de données vidéo en évitant de déplacer inutilement la caméra, et (2) de réduire les éventuels temps d’interruption vidéo lorsque la connexion réseau de la caméra bascule d’un point d’accès Wi-Fi (AP) à un autre.
- Tenez la caméra devant vous, au-dessus du niveau des yeux. Cela permet à tous les participants à distance de voir la majeure partie de votre environnement.
- Lorsque la caméra doit rester stable, utilisez le trépied et réglez-la à la bonne hauteur, de préférence au niveau des yeux.
- Connectez toujours la caméra à votre réseau Wi-Fi local lorsque cela est possible. Dans les zones sans accès Wi-Fi, utilisez le hotspot fourni ou le vôtre. Veillez à toujours éteindre le hotspot lorsqu’il n’est pas utilisé à l’intérieur, car sinon la caméra à 360° pourrait s’y connecter, ce que nous voulons éviter en intérieur. Veillez à ce que le point d’accès se trouve toujours dans une ligne directe avec la caméra à 360°, par exemple, ne le placez pas dans la poche arrière de votre pantalon, car votre corps ferait obstacle.
- Lorsque le débit de la caméra commence à descendre en dessous de 2 Mbps, marchez plus lentement ou arrêtez-vous complètement jusqu’à ce que le signal se stabilise à nouveau. Cela se produit généralement lorsque vous passez d’un point d’accès Wi-Fi à un autre. 
- Si vous savez que la connexion et la vidéo vont se dégrader lorsque vous vous déplacez vers un endroit précis (par exemple : en passant d’une zone de production intérieure à une zone extérieure), prévenez les participants à distance à l’avance.
- Si vous devez montrer un détail très précis ou un texte en petits caractères, vous pouvez vous approcher très près avec la caméra à 360° ; vous pouvez également utiliser votre propre smartphone ou celui d’un participant sur place pour rejoindre la réunion et présenter la caméra (arrière) de votre téléphone ou du sien.
- Si possible, nous recommandons qu’une personne supplémentaire soit présente sur place pour aider au partage de la caméra du smartphone décrit ci-dessus, car cela s’avère souvent utile, voire nécessaire.
- Idéalement, les utilisateurs de smartphones présents sur place devraient rejoindre la réunion (1) en mode « sur place » et (2) sur un réseau différent de celui utilisé par la caméra, afin de ne pas priver la caméra à 360° d’une bande passante de téléchargement essentielle.
- Tous les participants présents sur place qui se connectent depuis leur smartphone doivent être mis en sourdine, sauf s’ils prennent activement la parole.

### 6.4 Utilisation de la caméra sur place pour une capture rapide (enregistrement vidéo à 360° hors ligne)

- Les conseils ci-dessus, qui ne concernent pas la connectivité, s’appliquent également de manière générale à l’enregistrement hors ligne (par exemple, procédez lentement).
- Utilisez toujours un casque audio Bluetooth externe.
- Vérifiez que le GPS fonctionne lorsque cela est nécessaire.
- Anticipez ce que les spectateurs voudront voir, par exemple des détails : approchez-vous au plus près avec la caméra à 360° et attendez quelques instants.
- Posez la caméra et pointez-la vers les éléments que vous souhaitez mettre en avant. Si vous réglez le verrouillage de la direction sur « Non », vous pouvez même pointer la caméra à 360° vers un élément (par exemple, en utilisant l’objectif avant).  
- Si vous enregistrez pour un rapport généré par l’IA, consultez la section suivante.
- Vous enregistrez avec une Insta360 ? Utilisez l’Avatour Camera Control App pour capturer et mettre en ligne vos vidéos (voir les sections 5.4.3 et 5.4.4).

### 6.5 Obtenir les meilleurs résultats avec les rapports générés par l’IA {#ai-best-practice}

Gardez votre objectif final à l’esprit : votre rapport. Considérez votre visite guidée comme une instruction composée d’éléments audio et vidéo : plus elle est claire et bien structurée, plus l’IA sera en mesure de générer efficacement votre **rapport sur les actifs** (résumé exécutif, synthèse par emplacement, notes, thèmes, transcription) et, si vous utilisez un modèle d’inspection, votre **rapport sur l’espace de travail**.

**Avant la visite guidée**

- Utilisez toujours un périphérique audio Bluetooth externe : un signal audio clair est essentiel pour le traitement par l’IA.
- Planifiez l’itinéraire que vous souhaitez suivre.
- Si vous souhaitez obtenir un rapport sur l’espace de travail, téléchargez votre **modèle d’inspection** (dans la rubrique « Compte ») et sélectionnez-le comme **modèle de rapport** dans les paramètres de l’espace de travail. Familiarisez-vous avec ses sections et ses questions.

**Pendant la visite**

- Indiquez les informations générales (par exemple, nom du site, superficie du site, date de l’inspection) au début de la visite.
- Nommez chaque section du site (par exemple : pièce, zone, niveau) lorsque vous y entrez, et précisez lorsque vous en sortez. Visitez les sections les unes après les autres. Si vous revenez dans une section plus tard, indiquez que vous y êtes de retour – sinon, l’IA risque d’attribuer vos commentaires à la mauvaise section.
- Faites vos commentaires lorsque vous vous trouvez dans la bonne section et que les éléments sont visibles, afin que vos commentaires soient ancrés au bon moment dans la chronologie – et, si l’IA peut détecter l’objet, même à la bonne position dans la vidéo.
- Décrivez clairement les problèmes et les actions requises. L’IA détecte ces mentions et crée à partir de celles-ci des **notes générées par l’IA (preuves verbales implicites)**.
- Nommez l’objet concret sur lequel vous commentez tant qu’il est à l’écran : l’IA s’en sert pour positionner la note sur cet objet dans la vidéo.
- Pour vous assurer qu’une note est créée à un endroit précis, utilisez une commande vocale (« créer une note », « prendre une note » ou « insérer une note ») afin de générer une **note par commande vocale**.
- Si vous utilisez un modèle d’inspection, référez-vous à ses sections et à ses questions et utilisez la même terminologie, afin que l’IA puisse associer vos commentaires à celles-ci.
- Il n’est pas possible de prendre des mesures à partir de la vidéo : mesurez à l’aide d’un appareil adapté et lisez les valeurs à voix haute, en précisant les unités.
- Parlez fort et clairement, marquez une brève pause entre chaque élément et évitez les conversations parallèles – tout ce qui est dit est intégré à la transcription.

**Après la visite**

- Lors du téléchargement depuis la Galerie (sur le Pano X V2 ou dans l’Avatour Camera Control App), sélectionnez **Résumé IA** et **Améliorer la parole**.
- Validez les notes générées par l’IA dans le **tableau de bord de l’espace de travail**, puis positionnez-les et finalisez-les avec vos notes de commande vocale.
- Vérifiez les résumés et le rapport de l’espace de travail, puis modifiez-les si nécessaire. Les résultats générés par l’IA sont des brouillons destinés à être relus.

Plus vous aiderez l’IA pendant la visite guidée, moins votre rapport final nécessitera de modifications.



