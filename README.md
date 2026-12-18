# <img src="screenshots/logo_energetiquiz.png" alt="Logo EnergetiQuiz" width="52" align="absmiddle" /> EnergetiQuiz

Application Android de quiz pédagogique conçue pour les **tablettes en salle d'exposition** lors des visites de centrale nucléaire.

Ce dépôt public centralise :
- les **APK signés officiels** (dans la rubrique [Releases](https://github.com/serge-golovanow/EnergetiQuiz/releases)) ;
- l'**éditeur de questionnaires** ([`editeur_de_quiz_json.html`](https://serge-golovanow.github.io/EnergetiQuiz/editeur_de_quiz_json.html)), utilisable en ligne ou hors-ligne ;
- le catalogue [`versions.json`](./versions.json) utilisé par l'application pour les mises à jour automatiques (historique complet, tailles et empreintes SHA-256) ;
- la présentation visuelle et le journal des évolutions de l'application.

## Téléchargement rapide (nouvelle tablette)

<table>
  <tr>
    <td align="center" width="210">
      <a href="https://github.com/serge-golovanow/EnergetiQuiz/releases/latest/download/EnergetiQuiz-latest.apk">
        <img src="screenshots/qr_latest_apk.png" alt="QR Code téléchargement dernier APK EnergetiQuiz" width="180" />
      </a><br />
      <sub><b>Scanner sur une nouvelle tablette</b></sub>
    </td>
    <td>
      <p><b>Dernière version publiée : v1.0.13</b></p>
      <p>
        Scannez le QR code ci-contre avec l'appareil photo d'une tablette Android pour télécharger directement le dernier APK signé :
      </p>
      <ul>
        <li><b>Lien permanent (toujours la dernière version)</b> :<br />
          <a href="https://github.com/serge-golovanow/EnergetiQuiz/releases/latest/download/EnergetiQuiz-latest.apk">EnergetiQuiz-latest.apk</a>
        </li>
        <li><b>Archive versionnée actuelle</b> :<br />
          <a href="https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.13/EnergetiQuiz-v1.0.13-release.apk">EnergetiQuiz-v1.0.13-release.apk</a>
        </li>
      </ul>
      <p><sub>Android 7.0 (API 24) minimum. Les mises à jour ultérieures peuvent ensuite être lancées directement depuis le mode Administrateur de l'application (via GitHub ou clé USB).</sub></p>
    </td>
  </tr>
</table>

## Éditeur de questionnaires (en ligne et hors-ligne)

Un éditeur web autonome permet de créer, modifier et valider les fichiers `quiz.json` (et leurs illustrations) destinés à EnergetiQuiz :

- **Ouvrir l'éditeur en ligne** : [editeur_de_quiz_json.html (GitHub Pages)](https://serge-golovanow.github.io/EnergetiQuiz/editeur_de_quiz_json.html)
- **Utiliser l'éditeur hors-ligne** : téléchargez le fichier [`editeur_de_quiz_json.html`](https://raw.githubusercontent.com/serge-golovanow/EnergetiQuiz/main/editeur_de_quiz_json.html) (clic droit → *Enregistrer le lien sous…*), puis ouvrez-le directement dans votre navigateur — aucun serveur ni connexion Internet requis.

---

## Présentation de l'application

**EnergetiQuiz** accompagne les groupes scolaires et les visiteurs tout au long de leur découverte de l'espace d'exposition :

- **100 % autonome hors-ligne** : l'ensemble du questionnaire et de ses illustrations (SVG, PNG, WebP) est embarqué dans l'application ou stocké localement sur la tablette.
- **Ergonomie tablette en salle d'exposition** : affichage en mode portrait à fort contraste selon la charte graphique (3 camaïeux sur fond blanc), police **EDF2020**, adaptation de la taille du texte (`A-`, `A`, `A+`, `A++`) depuis l'accueil, grandes zones tactiles, mise en forme enrichie du texte (`**gras**`, `*italique*`, `__souligné__`) et zoom plein écran avec pincement et rotation paysage sur les schémas.
- **Parcours progressifs et thèmes libres** : plusieurs parcours adaptés au public (*Découverte*, *Exploration*, *Approfondissement*), chacun composé de thèmes réalisables dans l'ordre de la visite (ou directement en mode mono-thème sans tableau de bord intermédiaire) avec descriptions facultatives, sauvegarde et reprise de la progression.
- **Types de questions variés** :
  - **Choix unique** (`single_choice`) et **choix multiple** (`multiple_choice`) ;
  - **Relier les paires** (`matching`) par glisser-déposer au doigt ou par tap avec tracé vectoriel coloré ;
  - **Remettre dans le bon ordre** (`ordering`) par flèches mises en valeur ou glisser-déposer ;
  - **Placer en catégories** (`categorize`, 2 catégories ou plus) par glisser-déposer ou sélection rapide ;
  - **Texte à trous** (`fill_in_blanks`) par glisser-déposer, tap rapide ou menu déroulant, avec mots mélangés à usage unique et gestion des intrus.
- **Aides pédagogiques** :
  - Pictogrammes *« Dans l'exposition »* / *« Connaissances personnelles »* ;
  - **Indices facultatifs** (texte et/ou image) affichables à la demande ;
  - **Correction immédiate** avec explication pédagogique et défilement automatique (activable/désactivable).
- **Bilans et correction animateur** : bilan de thème avec encouragement et pastilles par question, bilan global pondéré, écran de correction pleine largeur avec filtrage erreurs/toutes, et option de réouverture du dernier bilan clôturé depuis l'accueil.
- **Mode Administrateur sécurisé (code PIN)** :
  - Réglage du feedback immédiat, du mélange des questions/propositions et du délai d'inactivité (1, 5, 10, 15, 20, 25 ou 30 min, avec sortie automatique fixe au bout d'1 min en mode administrateur sans perte de progression) ;
  - Mise à jour du questionnaire par **clé USB / dossier**, **archive `.zip`**, **URL distante** ou **scan de QR code** ;
  - Mise à jour de l'application depuis **GitHub Releases** (contrôle taille + SHA-256 + signature cryptographique, progression annulable, nouveautés cumulées et historique des versions) ou **hors-ligne par APK sur clé USB**, en conservant toujours le questionnaire personnalisé installé.

---

## Aperçus de l'application

<table>
  <tr>
    <td align="center" width="25%">
      <img src="screenshots/01_accueil.png" alt="Écran d'accueil" width="220" /><br />
      <sub><b>1. Accueil</b><br />Choix du parcours &amp; taille du texte</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/02_tableau_de_bord.png" alt="Tableau de bord d'un parcours" width="220" /><br />
      <sub><b>2. Tableau de bord</b><br />Suivi des thèmes (terminé, en cours, à faire)</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/03_question_qcm.png" alt="Question QCM avec feedback" width="220" /><br />
      <sub><b>3. QCM &amp; feedback</b><br />Schéma, pictogramme et explication</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/04_question_relier.png" alt="Question Relier les paires" width="220" /><br />
      <sub><b>4. Relier les paires</b><br />Glisser-déposer et liaisons colorées</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="screenshots/05_question_ordonner.png" alt="Question Remettre dans l'ordre" width="220" /><br />
      <sub><b>5. Remettre dans l'ordre</b><br />Flèches et glisser-déposer</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/06_question_categories.png" alt="Question Placer en catégories" width="220" /><br />
      <sub><b>6. Placer en catégories</b><br />Glisser-déposer et sélection rapide</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/07_question_texte_a_trous.png" alt="Question Texte à trous" width="220" /><br />
      <sub><b>7. Texte à trous</b><br />Glisser-déposer, tap rapide et intrus</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/08_zoom_image.png" alt="Zoom plein écran sur un schéma" width="220" /><br />
      <sub><b>8. Zoom plein écran</b><br />Pincement, légende et rotation paysage</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="screenshots/09_bilan_theme.png" alt="Résultat de thème" width="220" /><br />
      <sub><b>9. Résultat de thème</b><br />Score et pastilles question par question</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/10_bilan_parcours.png" alt="Bilan final du parcours" width="220" /><br />
      <sub><b>10. Bilan du parcours</b><br />Score global pondéré et détail par thème</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/11_correction_animateur.png" alt="Correction animateur pleine largeur" width="220" /><br />
      <sub><b>11. Correction animateur</b><br />Revue pleine largeur des réponses</sub>
    </td>
    <td align="center" width="25%">
      <img src="screenshots/12_mode_admin.png" alt="Mode Administrateur" width="220" /><br />
      <sub><b>12. Mode Administrateur</b><br />Paramètres, imports et mises à jour</sub>
    </td>
  </tr>
</table>

---

## Suivi des versions

| Version | `versionCode` | Date | Téléchargement | Nouveautés et évolutions |
| :---: | :---: | :---: | :---: | :--- |
| **1.0.13** | `100013` | 19/12/2026 | [APK v1.0.13](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.13/EnergetiQuiz-v1.0.13-release.apk) | Nouvelle icône et écran de démarrage EnergetiQuiz, mise en forme du texte (`**gras**`, `*italique*`, `__souligné__`) dans tout le questionnaire, parcours mono-thème directs, glisser-déposer pour « Relier les paires » et « Placer en catégories », zoom plein écran avec pincement et rotation paysage, descriptions facultatives sur les thèmes, défilement guidé, bilan de thème enrichi et écran de correction pleine largeur. |
| **1.0.12** | `100012` | 18/12/2026 | [APK v1.0.12](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.12/EnergetiQuiz-v1.0.12-release.apk) | Nouveau type de question **« Texte à trous »** (`fill_in_blanks`, glisser-déposer, tap rapide et menu déroulant sur chaque trou, mots toujours mélangés à usage unique avec gestion des intrus) et 3 nouveaux exercices intégrés. |
| **1.0.11** | `100011` | 17/12/2026 | [APK v1.0.11](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.11/EnergetiQuiz-v1.0.11-release.apk) | Nouvelle **charte graphique** (3 camaïeux bleu/orange/vert, fond blanc majoritaire et contraste renforcé) et **adaptation de la taille du texte** (`-1`, `Normal`, `+1`, `+2`) accessible en bas de l'accueil avec réinitialisation automatique au timeout ou reset. |
| **1.0.10** | `100010` | 17/12/2026 | [APK v1.0.10](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.0.10/EnergetiQuiz-v1.0.10-release.apk) | Mises à jour depuis les **releases GitHub** (`versions.json`) ou par **APK local / clé USB**, vérification SHA-256 et signature cryptographique, détection réseau préalable, barre de progression annulable, nouveautés cumulées et historique des versions en mode Administrateur. |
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

## Catalogue JSON des versions

- **[`versions.json`](https://raw.githubusercontent.com/serge-golovanow/EnergetiQuiz/main/versions.json)** :
  Contient la dernière version (`latest`, `latestVersionCode`) ainsi que la liste `versions` (du plus récent au plus ancien) avec `versionCode`, `versionName`, `releasedAt`, `apkFileName`, `apkUrl`, `sizeBytes`, `sha256` et `releaseNotes`. Ce fichier est lu directement par l'application à partir de la v1.0.10.

---

## Installation sur tablette Android

1. Scannez le **QR code** en haut de cette page (ou téléchargez le fichier `.apk` souhaité depuis le tableau ci-dessus / la page [Releases](https://github.com/serge-golovanow/EnergetiQuiz/releases)).
2. Ouvrez l'APK sur la tablette (Android 7.0 / API 24 minimum) et autorisez si nécessaire l'installation depuis cette source.
3. Les mises à jour ultérieures peuvent être installées directement depuis le **Mode Administrateur** (via GitHub ou clé USB) sans perdre les réglages ni le questionnaire personnalisé importé.
