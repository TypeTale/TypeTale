# TypeTale · Nouveautés

[简体中文](../../README.md#更新日志) · [繁體中文](../zh-Hant/CHANGELOG.md) · [English](../en-US/CHANGELOG.md) · [日本語](../ja-JP/CHANGELOG.md) · [한국어](../ko-KR/CHANGELOG.md) · [Español](../es-ES/CHANGELOG.md)<br>
[Português](../pt-BR/CHANGELOG.md) · [Tiếng Việt](../vi-VN/CHANGELOG.md) · **Français** · [Deutsch](../de-DE/CHANGELOG.md) · [Bahasa Indonesia](../id-ID/CHANGELOG.md) · [Русский](../ru-RU/CHANGELOG.md)

[Retour à TypeTale](./README.md) · [Historique complet en chinois simplifié](../../README.md#更新日志)

## v9.1.103

### 1. Modèles et génération

**1.1** Ajout de HappyWan au tarif réduit, standard et Prime, en 480p, 720p et 1080p pour des vidéos de 2 à 45 secondes.

| CNY par seconde à la sortie | 480p | 720p | 1080p |
| --- | ---: | ---: | ---: |
| HappyWan (Tarif réduit) | 0.15 | 0.30 | 0.60 |
| HappyWan | 0.26 | 0.51 | 1.02 |
| HappyWan Prime | 0.43 | 0.86 | 1.71 |

**1.2** Les modes Rapide et Haute qualité choisissent un modèle d’image disponible et basculent vers un autre en cas d’échec. Ajout de MiniMax H3 et omni-image-2.6 (flare et sunburst).

**1.3** Les modèles de langage proposent les modes Haute qualité et Économie. La liste simplifiée inclut MiniMax-M4 et step-5. Les anciens choix restent valables.

**1.4** Les deux modes de vidéo avec références acceptent des consignes pour la première et la dernière image. Noms des familles de modèles clarifiés dans Jimeng CLI.

**1.5** Transcodage plus compatible, réparation des écrans noirs à la demande et extraction plus précise de la dernière image.

**1.6** Un plan ne reste plus en cours de génération après un échec signalé par la plateforme.

### 2. Du texte à la vidéo

**2.1** Les nouveaux projets utilisent une seule consigne par plan, avec le style visuel et la demande de ne pas ajouter de sous-titres. Les anciens projets restent inchangés.

**2.2** Pour les plans qui se suivent dans une scène, une capture du décor précédent remplace la référence vidéo automatique.

**2.3** Évaluez la vidéo sous ses différentes versions. Les grands écrans offrent plus de place à la vidéo et au suivi des idées et de l’extraction.

**2.4** Les idées restent liées au projet et reprennent à sa réouverture. La limite de deux heures par lot est levée.

**2.5** Correction des échanges involontaires de ressources entre projets, des délais de chargement des modèles et estimations liés aux tarifs, de la fusion des scènes et de l’analyse de l’éclairage.

### 3. TypeTale Agent et création par IA

**3.1** Glissez des médias sur l’écran de création. L’Agent les analyse et crée le projet.

**3.2** Prise en charge de MiniMax-M4 et step-5. Chargement accéléré des conversations.

### 4. Vues personnalisées et atelier

**4.1** Poursuivez dans une nouvelle conversation. Les anciennes restent consultables en lecture seule. Le contexte réduit limite la consommation.

**4.2** Installez ou activez en un clic les extensions requises par une vue. Publiez ses dépendances privées en même temps sur le marché.

### 5. Canevas, Jimeng CLI et Skills

**5.1** Correction de la génération locale d’images, du renouvellement de session et de l’enregistrement des résultats. Le délai d’envoi au canevas passe à 3 minutes.

**5.2** Jimeng CLI attend le résultat ou une annulation manuelle, sans expiration.

**5.3** Correction des sauts de progression, de la reprise des tâches en cours et des fausses erreurs de création de projet.

### 6. Remontage vidéo, conversion de scénarios et export

**6.1** Fixez la durée maximale d’un plan. Détection de la durée et extraction des images, sous-titres et pistes audio plus fiables.

**6.2** La conversion en scénario affiche sa progression et gère les délais de réponse. Correction des séparateurs des modèles chiffrés, de l’analyse de secours et de la reprise après redémarrage.

**6.3** Correction des sous-titres incrustés dans les MP4 et des images de référence. Les dossiers vides ne s’ouvrent plus si rien ne peut être exporté.

## v9.1.88

### 1. Vues personnalisées et marché

**1.1** Ajoutez des vues aux projets, à la barre latérale, aux paramètres, à la bibliothèque et à l’écran de création.

**1.2** Dans l’atelier, créez ou modifiez une vue par dialogue avec l’IA, même après installation.

**1.3** Publiez, achetez, installez, mettez à jour ou désinstallez les vues du marché.

**1.4** Un appui long permet de réorganiser les boutons de navigation, des vues, de la bibliothèque et des paramètres. Masquez ou restaurez les boutons intégrés.

### 2. Canevas

**2.1** Le canevas local intégré s’ouvre plus vite, accélère le changement de vue et accueille les vues personnalisées.

### 3. Montage et export

**3.1** Export direct en MP4 avec choix de la résolution, de la cadence, du son original, des voix, de la musique et des sous-titres.

**3.2** Transitions, vitesse, sous-titres, fondus et import de médias locaux.

**3.3** Passez d’Eleven Music v2 à MiniMax Music 2.6 avec estimation en temps réel.

**3.4** Les aperçus et vignettes respectent le format, même en portrait.

**3.5** Correction des vidéos longues tronquées, de la lecture qui continuait hors page et des réglages de volume et de sourdine.

**3.6** Agrandissement vidéo plus rapide à l’export et correction des sélections multiples involontaires.

### 4. Langues

**4.1** Ajout du chinois traditionnel, de l’anglais, du japonais, du coréen, de l’espagnol, du portugais, du français, de l’allemand, du vietnamien, de l’indonésien et du russe, soit 12 langues au total.

**4.2** Exportez les modèles et importez les packs dans les paramètres. Les mises à jour conservent les packs.

### 5. Modèles et outils vidéo

**5.1** Ajout de Seedance 2.5 Flash pour la vidéo et des modèles de langage suivants sur TypeTale.

- OmniO-6.2-astra / OmniO-6.2-sol
- qwen4-max / qwen3.8-flash / qwen3.8-omni-flash
- GLM 5.2 / 5.3 / 5.3 Flash

**5.2** Continuité vidéo, détection et suppression automatiques des sous-titres et agrandissement vidéo en ligne.

### 6. TypeTale Agent

**6.1** Mode Agent ouvert à tous. F1 remplace le bouton de la barre de titre pour passer de l’atelier à l’Agent.

**6.2** Thèmes clair et sombre, mentions @, prise en compte des fiches sélectionnées à droite, onglets et saisie assistée.

**6.3** Exécution en arrière-plan, coût par tour et notification de fin. Par défaut, seules les actions payantes demandent confirmation.

**6.4** Copiez un Skill vers un outil externe en un clic. Glissez ou collez les archives et dossiers à importer.

### 7. Du texte à la vidéo

**7.1** Choisissez les modèles d’image et de vidéo et la durée maximale. Si la limite diminue, revenez au modèle précédent ou ne traitez que les plans compatibles.

**7.2** Téléchargez toutes les images des éléments et enregistrez-les automatiquement. Changez de version par plan et reprenez la génération des consignes après interruption.

**7.3** Les variantes peuvent reprendre l’image du personnage principal. Les plans sans référence sont ignorés avec un avertissement avant de poursuivre.

**7.4** Correction des voix inaudibles en aperçu, de la progression figée au retour et des déconnexions lors des longues conversions.

### 8. Création avec les Skills

**8.1** Trois étapes subsistent après suppression du contrôle qualité, à savoir scénario, extraction des ressources et découpage. Les consignes restent modifiables.

**8.2** La liste officielle se limite aux Skills sélectionnés et aux outils de l’assistant.

### 9. Autres améliorations et correctifs

**9.1** Suppression de la page de traitement de texte et de son raccourci.

**9.2** Filtrez les modèles de consignes par origine officielle, chiffrement ou catégorie de modèle. Créez vos catégories.

**9.3** Joignez jusqu’à 9 images ou vidéos et consultez les médias du support dans vos retours.

**9.4** Démarrage accéléré. Correction des filtres de plans quand la barre est réduite, des éléments en double et du récapitulatif des frais.

**9.5** Ajout de 80 voix prédéfinies.

**9.6** Modifiez la durée sous le bouton de génération.

**9.7** Un clic droit sur une action de plan ouvre le traitement par lots correspondant.

## v9.1.69

### 1. Canevas

**1.1** Le canevas web intégré reprend le compte et les fonctions du site.

**1.2** Tous les plans apparaissent à l’ouverture. Un clic droit permet de retrouver un plan sur le canevas.

**1.3** Créez des plans sur le canevas. Les images des personnages, décors et accessoires se synchronisent dans les deux sens.

### 2. Modèles vidéo

**2.1** MiniMax H3 Express coûte 0,01 CNY par seconde. Rapide et économique, il offre une qualité standard en 480p ou 608p avec texte ou références visuelles, sans référence audio.

**2.2** Ajout de MiniMax H3 Pro en 480p, 768p, 1080p et 2K. Le 768p ne repasse plus en 480p.

**2.3** La version promotionnelle exige au moins 3 secondes et abandonne les images de début et de fin et la synchronisation labiale. Les réglages existants sont adaptés.

**2.4** Résolution, format et durée sont partagés entre les projets ouverts utilisant le même modèle.

### 3. Personnages, décors et accessoires

**3.1** Suppression par lots et mise des images à la corbeille.

**3.2** Import et export JSON pour changer d’ordinateur.

**3.3** La réouverture ne relance plus les images en cours de génération.

### 4. Du texte à la vidéo

**4.1** Styles classés en prises de vues réelles, 3D et 2D. Les projets conservent les anciens styles.

**4.2** Le découpage respecte le format choisi. Les dialogues déterminent les durées manquantes au lieu de regrouper les plans par blocs de 5 secondes.

**4.3** Les nouvelles tentatives et déconnexions ne génèrent ni ne facturent deux fois les plans déjà envoyés ou terminés.

**4.4** Réutiliser la vidéo précédente conserve les images de référence.

**4.5** Les vidéos restent visibles après réouverture. Une génération interrompue peut reprendre.

**4.6** Les boutons se désactivent pendant la tâche précédente sans alertes répétées.

**4.7** La procédure s’arrête et explique les références absentes, le solde insuffisant ou la clé manquante.

### 5. Création avec les Skills

**5.1** Scénario, extraction des ressources, découpage puis création du projet.

**5.2** Le texte réparti entre les plans restitue le scénario. Le premier Skill détermine le format.

**5.3** L’annulation arrête aussitôt la facturation. Le travail inachevé peut reprendre.

### 6. Assistant IA

**6.1** Comparez les textes et consignes révisés et annulez chaque modification séparément.

**6.2** La mise en file clôt le tour. Le résultat revient ensuite dans la conversation.

**6.3** Recherche sur le Web.

### 7. Inférence, génération et comptes

**7.1** Les plans voisins incluent à nouveau leurs consignes.

**7.2** Les consignes tronquées ne sont plus enregistrées. Les résultats reçus sont conservés même en cas de déconnexion.

**7.3** Les fichiers téléchargés qui ne sont pas des vidéos sont signalés. Les vidéos endommagées peuvent être téléchargées à nouveau.

**7.4** Le solde apparaît avec une clé TypeTale. Les recharges rapprochées ne demandent plus de se reconnecter.

**7.5** La progression de l’accueil inclut les plans dont la vidéo est prête.

[Historique complet en chinois simplifié](../../README.md#更新日志) · [Retour à TypeTale](./README.md)
