# EnergetiQuiz

Application Android de quiz pédagogique conçue pour les **tablettes en salle d'exposition** lors des visites de centrale nucléaire.

Ce dépôt public centralise :
- les **APK signés officiels** (dans la rubrique [Releases](https://github.com/serge-golovanow/EnergetiQuiz/releases)) ;
- les fichiers de suivi [`versions.json`](./versions.json) (historique complet avec empreintes SHA-256) et [`version.json`](./version.json) (dernière version publiée) ;
- la présentation visuelle et le journal des évolutions de l'application.

> **Téléchargement direct (dernière version — v1.0.9)** :
> [EnergetiQuiz-v1.0.9-release.apk](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.9/EnergetiQuiz-v1.0.9-release.apk)

---

## Présentation de l'application

**EnergetiQuiz** accompagne les groupes scolaires et les visiteurs tout au long de leur découverte de l'espace d'exposition :

- **100 % autonome hors-ligne** : l'ensemble du questionnaire et de ses illustrations (SVG, PNG, WebP) est embarqué dans l'application ou stocké localement sur la tablette.
- **Ergonomie tablette en salle d'exposition** : affichage en mode portrait à fort contraste, police officielle **EDF2020**, grandes zones tactiles et zoom plein écran sur les schémas.
- **Parcours progressifs et thèmes libres** : plusieurs parcours adaptés au public (*Découverte*, *Exploration*, *Approfondissement*), chacun composé de thèmes réalisables dans l'ordre de la visite avec sauvegarde et reprise de la progression.
- **Types de questions variés** :
  - **Choix unique** (`single_choice`) et **choix multiple** (`multiple_choice`) ;
  - **Relier les paires** (`matching`) avec tracé vectoriel coloré ;
  - **Remettre dans le bon ordre** (`ordering`) par flèches ou glisser-déposer ;
  - **Placer en catégories** (`categorize`, 2 catégories ou plus).
- **Aides pédagogiques** :
  - Pictogrammes *« Dans l'exposition »* / *« Connaissances personnelles »* ;
  - **Indices facultatifs** (texte et/ou image) affichables à la demande ;
  - **Correction immédiate** avec explication pédagogique (activable/désactivable).
- **Bilan pour les animateurs** : score global pondéré, détail par thème, revue complète des réponses et des erreurs, et option de réouverture du dernier bilan clôturé depuis l'accueil.
- **Mode Administrateur sécurisé (code PIN)** :
  - Réglage du feedback immédiat, du mélange des questions/propositions et du délai d'inactivité (1, 5, 10, 15, 20, 25 ou 30 min, avec sortie automatique fixe au bout d'1 min en mode administrateur sans perte de progression) ;
  - Mise à jour du questionnaire par **clé USB / dossier**, **archive `.zip`**, **URL distante** ou **scan de QR code** ;
  - Vérification automatique des mises à jour de l'application et du questionnaire (en conservant toujours le questionnaire personnalisé installé).

---

## Aperçus de l'application

<table>
  <tr>
    <td align="center" width="25%">
      <img src="screenshots/01_accueil.png" alt="Écran d'accueil" width="220" /><br />
      <sub><b>1. Accueil</b><br />Choix du parcours</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/02_tableau_de_bord.png" alt="Tableau de bord d'un parcours" width="220" /><br />
      <sub><b>2. Tableau de bord</b><br />Suivi des thèmes (terminé, en cours, à faire)</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/03_question_qcm.png" alt="Question QCM avec feedback" width="220" /><br />
      <sub><b>3. QCM &amp; feedback</b><br />Pictogramme, indice et explication</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/04_question_relier.png" alt="Question Relier les paires" width="220" /><br />
      <sub><b>4. Relier les paires</b><br />Associations visuelles</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="screenshots/05_question_ordonner.png" alt="Question Remettre dans l'ordre" width="220" /><br />
      <sub><b>5. Remettre dans l'ordre</b><br />Flèches et glisser-déposer</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/06_question_categories.png" alt="Question Placer en catégories" width="220" /><br />
      <sub><b>6. Placer en catégories</b><br />2 catégories ou plus</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/07_bilan_parcours.png" alt="Bilan du parcours" width="220" /><br />
      <sub><b>7. Bilan final</b><br />Score pondéré &amp; correction animateur</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/08_mode_admin.png" alt="Panneau administrateur" width="220" /><br />
      <sub><b>8. Mode Administrateur</b><br />Paramètres, imports et mises à jour</sub>
    </td>
  </tr>
</table>

---

## Suivi des versions

| Version | `versionCode` | Date | Téléchargement | Nouveautés et évolutions |
| :---: | :---: | :---: | :---: | :--- |
| **1.0.9** | `100009` | 17/12/2026 | [APK v1.0.9](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.9/EnergetiQuiz-v1.0.9-release.apk) | Nouveau type de question **« Placer en catégories »** (`categorize`, 2 catégories ou plus) et nouveaux exercices intégrés. |
| **1.0.8** | `100008` | 16/12/2026 | [APK v1.0.8](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.8/EnergetiQuiz-v1.0.8-release.apk) | Intégration de la police **EDF2020** dans toute l'application et mise à jour du questionnaire intégré. |
| **1.0.7** | `100007` | 16/12/2026 | [APK v1.0.7](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.7/EnergetiQuiz-v1.0.7-release.apk) | Nouveau type de question **« Remettre dans le bon ordre »** (`ordering`, flèches et glisser-déposer) avec un exercice dédié par parcours. |
| **1.0.6** | `100006` | 16/12/2026 | [APK v1.0.6](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.6/EnergetiQuiz-v1.0.6-release.apk) | Ajout d'**indices facultatifs** (texte et/ou image) sur les questions, affichables à la demande via un bouton dédié. |
| **1.0.5** | `100005` | 16/12/2026 | [APK v1.0.5](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.5/EnergetiQuiz-v1.0.5-release.apk) | Délai d'inactivité affiné (1 min fixe en admin sans perte de progression, paliers 1/5/10..30 min, retour accueil puis nettoyage complet sur l'accueil) et bouton de réinitialisation sur l'accueil. |
| **1.0.4** | `100004` | 16/12/2026 | *Archive interne* | Vérification automatique des mises à jour de l'application et du questionnaire au démarrage et à l'entrée du mode admin, conservation du questionnaire actif lors des mises à jour, affichage des notes de version. |
| **1.0.3** | `100003` | 16/12/2026 | *Archive interne* | Configuration de l'URL de base de mise à jour applicative et fiabilisation du téléchargement/installation d'APK. |
| **1.0.2** | `100002` | 16/12/2026 | *Archive interne* | Versionning sémantique automatisé (`major.minor.patch` → `versionCode`), nommage versionné des APK, génération automatique de `version.json` et détection de mise à jour au lancement. |
| **1.0.1** | `100001` | — | *Archive interne* | Mise en place du type de question **« Relier les paires »** (`matching`), des pictogrammes *Dans l'exposition* / *Connaissances*, de l'import par QR code / URL / `.zip` / USB et de la réouverture du dernier bilan. |
| **1.0.0** | `1` | — | *Archive interne* | Version initiale : parcours et thèmes indépendants, QCM choix unique et multiple, zoom d'images, bilan pondéré pour animateurs, mode administrateur par PIN et questionnaire embarqué. |

---

## Fichiers JSON de distribution

- **Historique complet** : [`versions.json`](https://raw.githubusercontent.com/serge-golovanow/EnergetiQuiz/main/versions.json)
  Contient la dernière version (`latest`, `latestVersionCode`) ainsi que la liste `versions` (du plus récent au plus ancien) avec `versionCode`, `versionName`, `releasedAt`, `apkFileName`, `apkUrl`, `sizeBytes`, `sha256` et `releaseNotes`.
- **Dernière version seule** : [`version.json`](https://raw.githubusercontent.com/serge-golovanow/EnergetiQuiz/main/version.json)
  Format léger compatible directement avec le vérificateur de mise à jour embarqué dans l'application.

---

## Installation sur tablette Android

1. Téléchargez le fichier `.apk` souhaité depuis le tableau ci-dessus ou la page [Releases](https://github.com/serge-golovanow/EnergetiQuiz/releases).
2. Ouvrez l'APK sur la tablette (Android 7.0 / API 24 minimum) et autorisez si nécessaire l'installation depuis cette source.
3. Les mises à jour ultérieures peuvent être installées par-dessus une version existante sans perdre les réglages administrateur ni le questionnaire personnalisé importé.
