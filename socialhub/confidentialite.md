# Politique de confidentialité de Diffyo

Dernière mise à jour : 21 décembre 2026

Diffyo est édité par la SAS EOLG, 12 rue des Genêts, 30900 Nîmes, immatriculée au RCS de Nîmes sous le numéro 107 858 607, responsable de cette politique.

Diffyo est une application macOS qui publie vos vidéos Google Drive sur YouTube, Facebook, Instagram et TikTok. Elle fonctionne sur votre Mac. L’éditeur ne reçoit pas vos vidéos et ne conserve aucun de vos jetons d’accès. Son relais de connexion les traite quelques instants, comme expliqué plus bas. Si vous activez la vue partagée, un résumé chiffré est déposé sur son stockage.

## Données utilisées

| Donnée | Pourquoi | Où elle reste |
| --- | --- | --- |
| Jetons d’accès Google, Meta et TikTok | Agir sur vos comptes avec votre accord | Trousseau macOS de votre Mac |
| Noms et identifiants de vos comptes, chaînes et Pages | Afficher vos comptes et leur langue | Base SQLite sur votre Mac |
| Références des vidéos choisies dans Drive ou sur votre Mac (identifiant, nom, taille, miniature) | Préparer vos publications | Base SQLite sur votre Mac |
| Titres, descriptions, légendes, dates de programmation et résultats des envois | Publier, programmer et suivre les envois | Base SQLite sur votre Mac |
| Statistiques de vos comptes (abonnés, vues, interactions) | Afficher l’accueil et l’onglet Statistiques | Relevés quotidiens gardés 90 jours sur votre Mac, chiffres détaillés réutilisés pendant six heures |
| Commentaires reçus sous vos vidéos (nom de l’auteur, texte, date) et vos réponses | Les afficher, vous permettre d’y répondre, et de publier ou refuser ceux que YouTube garde cachés | Base SQLite sur votre Mac |
| Fichier vidéo | L’envoyer à la plateforme choisie | Copie temporaire sur votre Mac, ou sur votre serveur d’envoi si vous en utilisez un, supprimée après l’envoi |

La base se trouve dans `~/Library/Application Support/fr.socialhub.desktop/`. Diffyo ne contient ni publicité, ni mesure d’audience, ni outil de suivi.

## Accès demandés

**Google**
- `drive.readonly` : parcourir vos dossiers Drive et lire les vidéos que vous choisissez. Diffyo ne modifie, ne supprime et ne partage aucun fichier Drive.
- `youtube.readonly` : identifier votre chaîne, suivre vos vidéos et lire leurs statistiques.
- `youtube.upload` : envoyer les vidéos et miniatures que vous validez.
- `youtube.force-ssl`, demandé à la connexion et que vous pouvez laisser décoché : lire les commentaires de vos vidéos et publier ceux que vous validez.

**Meta**
- `pages_show_list`, `pages_read_engagement`, `pages_manage_posts` : lister vos Pages Facebook et y publier les vidéos que vous validez.
- `instagram_basic`, `instagram_content_publish` : identifier vos comptes Instagram professionnels et y publier les Reels que vous validez.
- `read_insights`, `instagram_manage_insights` : lire les statistiques de vos Pages et comptes Instagram.
- `pages_manage_engagement`, `instagram_manage_comments`, si vous les accordez : lire les commentaires et publier ceux que vous validez.
- `business_management`, si vos Pages dépendent d’un portefeuille professionnel : les retrouver dans la liste.

**TikTok**
- Identifier votre compte professionnel, publier les vidéos que vous validez et lire leurs statistiques.
- Lire et publier des commentaires, seulement si vous l’autorisez.

Rien n’est publié sans une action de votre part dans l’application.

## Utilisation limitée des données Google

L’utilisation et le transfert par Diffyo des informations reçues des API Google respectent les [règles relatives aux données utilisateur des services d’API Google](https://developers.google.com/terms/api-services-user-data-policy), y compris les exigences d’utilisation limitée. Ces données servent uniquement aux fonctions décrites ici. Elles ne sont ni transmises à des tiers, ni lues par des personnes, sauf si vous le décidez vous-même en partageant votre vue ou en connectant un assistant IA. Elles ne sont ni vendues, ni utilisées pour de la publicité, ni utilisées par Diffyo pour entraîner des modèles d’intelligence artificielle.

## Services contactés

Diffyo échange directement avec les API de Google (Drive, YouTube Data, YouTube Analytics), de Meta (Graph API) et de TikTok (API for Business) pour le compte de l’utilisateur connecté. Pour rechercher une mise à jour, l’application télécharge un fichier public sur Google Cloud. Comme pour toute connexion Internet, ces services voient l’adresse IP de votre Mac, selon leurs propres règles de confidentialité.

Pour connecter Facebook, Instagram et TikTok, un relais hébergé sur Google Cloud échange le code d’autorisation contre un jeton et le transmet aussitôt à votre application. Il sert aussi à renouveler les accès TikTok. Le relais garde l’autorisation quelques instants en mémoire et ne l’écrit pas sur disque.

Pour publier sur TikTok, Diffyo met la vidéo à disposition par un lien temporaire et impossible à deviner, que TikTok utilise pour la récupérer. Ce lien passe par un tunnel Cloudflare et cesse de fonctionner après l’envoi, au bout de 20 minutes environ au maximum.

## Serveur d’envoi

Le serveur d’envoi est facultatif et désactivé par défaut. C’est une machine que vous installez et contrôlez vous-même, pour publier quand votre Mac est éteint. Si vous l’activez, Diffyo lui transmet les vidéos Instagram et TikTok programmées, leurs textes, les commentaires programmés et les accès nécessaires. Le serveur chiffre ces accès et les supprime à la fin de l’envoi. S’il a dû renouveler un accès TikTok, il en garde une copie chiffrée jusqu’à ce que votre Mac l’ait reprise, pendant 30 jours au maximum. L’éditeur n’a pas accès à votre serveur.

## Assistant IA

Diffyo peut être relié à un assistant IA de votre choix, installé sur votre Mac. Cette connexion est facultative. L’assistant peut alors lire les noms de vos comptes et de vos vidéos, vos publications, vos statistiques et vos commentaires. Il ne reçoit jamais vos jetons d’accès et ne peut rien publier sans votre validation. Les données qu’il lit sont traitées par son fournisseur, selon ses propres règles de confidentialité.

## Vue partagée

La vue partagée est désactivée par défaut. Si vous créez un code, ou si vous choisissez de partager vos chiffres après en avoir saisi un, Diffyo dépose toutes les dix minutes un résumé sur un stockage Google Cloud réservé à Diffyo : noms des comptes, statistiques, titres et miniatures des vidéos, noms des fichiers publiés et dates prévues. Le résumé est chiffré sur votre Mac avec une clé que l’éditeur et Google ne possèdent pas. Seule la personne à qui vous donnez le code peut le lire. Il est effacé quand vous arrêtez le partage ou désactivez **Partager mes chiffres**, et au plus tard 30 jours après le dernier dépôt.

## Vos choix

- **Déconnecter un compte** dans Diffyo supprime son jeton du Trousseau et demande sa révocation à la plateforme.
- **Retirer l’accès** à tout moment depuis votre [compte Google](https://myaccount.google.com/connections) les [paramètres Facebook](https://www.facebook.com/settings?tab=business_tools) ou les réglages de votre compte TikTok.
- **Effacer toutes les données** : désinstallez Diffyo, supprimez le dossier `~/Library/Application Support/fr.socialhub.desktop/` et les éléments « Diffyo » du Trousseau.
- **Sauvegardes** : un export ne contient pas les jetons. Vous en gardez la maîtrise.

## Conservation et sécurité

Les données restent sur votre Mac tant que vous ne les supprimez pas. Les jetons sont protégés par le Trousseau macOS. Les échanges avec Google, Meta et TikTok sont chiffrés en HTTPS. Les copies temporaires de vidéos sont supprimées après chaque opération, et celles laissées par une interruption sont nettoyées au démarrage suivant.

## Contact

Pour toute question sur cette politique ou vos données, écrivez à [contact@datimmo.net](mailto:contact@datimmo.net). Toute modification de cette politique sera publiée sur cette page, avec sa date.
