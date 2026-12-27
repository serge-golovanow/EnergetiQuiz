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
      <p><b>Dernière version publiée : v1.1.2</b></p>
      <p>
        Scannez le QR code ci-contre avec l'appareil photo d'une tablette Android pour télécharger directement le dernier APK signé :
      </p>
      <ul>
        <li><b>Lien permanent (toujours la dernière version)</b> :<br />
          <a href="https://github.com/serge-golovanow/EnergetiQuiz/releases/latest/download/EnergetiQuiz-latest.apk">EnergetiQuiz-latest.apk</a>
        </li>
        <li><b>Archive versionnée actuelle</b> :<br />
          <a href="https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.1.2/EnergetiQuiz-v1.1.2-release.apk">EnergetiQuiz-v1.1.2-release.apk</a>
        </li>
      </ul>
      <p><sub>Android 7.0 (API 24) minimum. Les mises à jour ultérieures peuvent ensuite être lancées directement depuis le mode Administrateur de l'application (via GitHub ou clé USB).</sub></p>
    </td>
  </tr>
</table>

## Éditeur de questionnaires (en ligne et hors-ligne)

Un éditeur web autonome permet de créer, modifier et valider les fichiers `quiz.json` (y compris le masquage d'éléments `hidden` et la vérification des médias avec détection des formats non pris en charge et avertissements de compatibilité codecs) destinés à EnergetiQuiz :

- **Ouvrir l'éditeur en ligne** : [editeur_de_quiz_json.html (GitHub Pages)](https://serge-golovanow.github.io/EnergetiQuiz/editeur_de_quiz_json.html)
- **Utiliser l'éditeur hors-ligne** : téléchargez le fichier [`editeur_de_quiz_json.html`](https://raw.githubusercontent.com/serge-golovanow/EnergetiQuiz/main/editeur_de_quiz_json.html) (clic droit → *Enregistrer le lien sous...*) ou récupérez-le depuis la dernière [Release](https://github.com/serge-golovanow/EnergetiQuiz/releases), puis ouvrez-le directement dans votre navigateur — aucun serveur ni connexion Internet requis.

---

## Présentation de l'application

**EnergetiQuiz** accompagne les groupes scolaires et les visiteurs tout au long de leur découverte de l'espace d'exposition :

- **100 % autonome hors-ligne** : les questionnaires et tous leurs médias sont embarqués ou stockés localement sur la tablette.
- **Médias riches, lecteur dynamique et volume unifié** : prise en charge des **images** (SVG, PNG, JPEG, WebP), **GIF animés**, **vidéos** (`.mp4`, `.webm`, `.mkv`, `.mov`, `.m4v`), **commentaires audio** (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.opus`, `.aac`), **documents PDF** (aperçu ciblé par page et visionneuse plein écran avec zoom et pagination) et **sous-titres WebVTT** (gras, italique, souligné, réajustement automatique sur 2 lignes). Plusieurs médias peuvent être associés à une même question ou explication via des onglets, avec **agrandissement dynamique en pleine largeur** pendant la lecture vidéo (hauteur plafonnée à la largeur en portrait, retour à la taille compacte en fin de lecture), **contrôle du volume synchronisé avec les boutons physiques (`AudioManager`)**, lecture/pause par appui simple et plein écran avec rotation par double appui.
- **Ergonomie tablette & accessibilité** : affichage immersif plein écran, **thème clair (`#F7F7F7`) et thème sombre (`#080808`)** persistés au choix depuis l'accueil, police **EDF2020**, adaptation de la taille du texte (`A-`, `A`, `A+`, `A++`), grandes zones tactiles, mise en forme enrichie du texte (`**gras**`, `*italique*`, `__souligné__`) et zoom plein écran par pincement.
- **Bibliothèque multi-packs & parcours progressifs** : plusieurs questionnaires peuvent être installés et activés simultanément (sélecteur automatique sur l'accueil au-delà d'un pack actif). Chaque questionnaire propose un ou plusieurs parcours adaptés au public, composés de thèmes réalisables dans l'ordre de la visite (ou lancés directement en mode mono-thème sans tableau de bord intermédiaire), avec sauvegarde/reprise de la progression et possibilité de masquer temporairement des parcours, thèmes ou questions (`hidden`).
- **Types de questions variés** :
  - **Choix unique** (`single_choice`) et **choix multiple** (`multiple_choice`) ;
  - **Relier les paires** (`matching`) par glisser-déposer au doigt ou par tap avec tracé vectoriel coloré et déliaison rapide (`×`) ;
  - **Remettre dans le bon ordre** (`ordering`) par flèches mises en valeur ou glisser-déposer ;
  - **Placer en catégories** (`categorize`, 2 catégories ou plus) par glisser-déposer ou sélection rapide ;
  - **Texte à trous** (`fill_in_blanks`) par glisser-déposer, tap rapide ou menu déroulant, avec mots mélangés à usage unique et gestion des intrus.
- **Navigation entre les questions** : 3 modes configurables en mode Administrateur (*Ordre imposé*, *Passer et revenir* par défaut avec bouton **« Plus tard »** et pastilles cliquables orange, ou *Navigation libre* entre toutes les questions), avec conservation des brouillons en cours.
- **Aides pédagogiques & correction après validation (4 modes)** :
  - Pictogrammes *« Dans l'exposition »* / *« Connaissances personnelles »* ;
  - **Indices facultatifs** (texte et/ou média) affichables à la demande ;
  - **Correction après validation** configurable selon 4 modes : *Aucune correction immédiate* (défaut), *Correction immédiate*, *Réessai si erreur (sans solution)* ou *Réessai si erreur (avec correction)*, avec nombre maximal de réessais (`1`, `2`, `3` ou `Illimité`) et **guidage partiel optionnel** avant réessai sur les questions complexes.
- **Bilans et correction animateur** : bilan de thème avec encouragement et pastilles par question, bilan global pondéré, **suivi des erreurs corrigées après réessai** et des **indices consultés** (mentions dédiées et marqueurs sur les pastilles aux bilans, filtres contextuels *Erreurs* / *Corrigées* / *Indices* dans l'écran de correction animateur, et historique des essais erronés avant la réponse finale), et réouverture du dernier bilan clôturé depuis l'accueil.
- **Mode kiosque (2 niveaux), mise en veille & plafond sonore** :
  - **Niveau 1** : épinglage d'écran Android et définition d'EnergetiQuiz comme écran d'accueil par défaut ;
  - **Niveau 2 (Device Owner / Lock Task)** : verrouillage inviolable sans code PIN système, avec guide ADB intégré dans le panneau administrateur et suspension automatique temporaire lors d'un import de fichier ou d'une mise à jour APK ;
  - **Délai système de mise en veille de l'écran** configurable directement dans le panneau (`10` à `30 min` par pas de `5 min`, silencieux en Device Owner ou via autorisation système en Niveau 1) ;
  - **Volume maximal de la tablette** plafonnable de `50 %` à `100 %` par pas de `5 %` (`75 %` par défaut) dans toute l'application et sur les boutons physiques, avec bridage automatique au lancement d'un média sans jamais augmenter un volume inférieur.
- **Mode Administrateur sécurisé (code PIN)** :
  - Interface dense par défaut avec **descriptions `(i)` dépliables** (mode complet via *Afficher les infos*), **barre d'accès rapide fixe adaptative** et statuts en ligne (catalogue et mise à jour APK) vérifiés dès l'ouverture ;
  - Réglage complet de la correction après validation, de la navigation entre questions, du mélange des questions/réponses, de l'autorisation du thème sombre et de la taille de police, du mode kiosque et du délai d'inactivité (1 à 30 min pour les visiteurs ; délais Admin dédiés de 1 min sur le PIN, 2 min sur le panneau et 5 min lorsqu'une modale ou un téléchargement APK est en cours) ;
  - **Catalogue en ligne (`quizzes.json`)**, **scan de QR code (URL HTTPS)**, **clé USB** ou **archive `.zip` locale**, avec téléchargements résumables, progression harmonisée en `Mo` du téléchargement et de l'extraction ZIP, vérification intégrale du JSON et des médias, et arborescence dépliable des parcours/thèmes ;
  - Mise à jour de l'application depuis **GitHub Releases** (contrôle taille + SHA-256 + signature cryptographique, progression annulable, nouveautés cumulées et historique des versions) ou **hors-ligne par APK sur clé USB**, en conservant toujours les questionnaires installés.

---

## Installation sur tablette Android

1. Scannez le **QR code** en haut de cette page (ou téléchargez le fichier `.apk` souhaité depuis le tableau de suivi des versions ci-dessous / la page [Releases](https://github.com/serge-golovanow/EnergetiQuiz/releases)).
2. Ouvrez l'APK sur la tablette (Android 7.0 / API 24 minimum) et autorisez si nécessaire l'installation depuis cette source.
3. Les mises à jour ultérieures peuvent être installées directement depuis le **Mode Administrateur** (via GitHub ou clé USB) sans perdre les réglages ni les questionnaires installés.

---

## Aperçus de l'application

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/01_accueil.png" alt="Écran d'accueil" width="340" /><br />
      <sub><b>1. Accueil</b><br />Choix du parcours, thème clair/sombre &amp; taille du texte</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/02_tableau_de_bord.png" alt="Tableau de bord d'un parcours" width="340" /><br />
      <sub><b>2. Tableau de bord</b><br />Suivi des thèmes (terminé, en cours, à faire)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/03_question_qcm_video.png" alt="QCM choix unique avec vidéo sous-titrée" width="340" /><br />
      <sub><b>3. QCM &amp; vidéo sous-titrée</b><br />Lecteur WebVTT et onglets multimédias</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/04_question_qcm_audio.png" alt="QCM choix multiple avec audio sous-titré en thème sombre" width="340" /><br />
      <sub><b>4. Choix multiple &amp; audio</b><br />Audio sous-titré <i>(thème sombre)</i></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/05_question_relier.png" alt="Question Relier les paires" width="340" /><br />
      <sub><b>5. Relier les paires</b><br />Schéma SVG, liaisons colorées et déliaison individuelle</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/06_question_ordonner.png" alt="Question Remettre dans l'ordre avec GIF animé en thème sombre" width="340" /><br />
      <sub><b>6. Remettre dans l'ordre</b><br />GIF animé et classement <i>(thème sombre)</i></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/07_question_categories.png" alt="Question Placer en catégories avec PDF" width="340" /><br />
      <sub><b>7. Placer en catégories</b><br />Carte PDF, glisser-déposer et sélection rapide</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/08_question_texte_a_trous.png" alt="Question Texte à trous avec indice SVG en thème sombre" width="340" /><br />
      <sub><b>8. Texte à trous &amp; indice</b><br />Indice SVG déplié et intrus <i>(thème sombre)</i></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/09_zoom_pdf.png" alt="Visionneuse PDF plein écran" width="340" /><br />
      <sub><b>9. Visionneuse PDF</b><br />Lecture plein écran, zoom et pagination</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/15_navigation_reessai.png" alt="Navigation entre questions et réessai avec guidage partiel" width="340" /><br />
      <sub><b>10. Navigation &amp; réessai si erreur</b><br />Pastille mise de côté, guidage partiel et choix de réessayer</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/10_bilan_theme.png" alt="Bilan de fin de thème avec suivi des réponses corrigées" width="340" /><br />
      <sub><b>11. Bilan de thème</b><br />Score, pastilles par question et indication des erreurs corrigées</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/11_bilan_parcours.png" alt="Bilan final du parcours en thème sombre" width="340" /><br />
      <sub><b>12. Bilan du parcours</b><br />Score global, détail par thème et erreurs corrigées <i>(thème sombre)</i></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/12_correction_animateur.png" alt="Correction animateur avec filtre Corrigées et historique des essais" width="340" /><br />
      <sub><b>13. Correction animateur</b><br />Filtres Erreurs / Corrigées / Toutes et détail des essais erronés</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/13_mode_admin.png" alt="Mode Administrateur v1.1.1 : correction après validation et navigation" width="340" /><br />
      <sub><b>14. Mode Administrateur</b><br />Correction après validation (4 modes), réessais et navigation</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/16_mode_kiosque_admin.png" alt="Mode kiosque et verrouillage tablette en thème sombre" width="340" /><br />
      <sub><b>15. Mode kiosque &amp; verrouillage</b><br />Niveaux 1 &amp; 2 (Device Owner), écran allumé et guide ADB <i>(thème sombre)</i></sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/14_catalogue_en_ligne.png" alt="Catalogue des questionnaires en ligne" width="340" /><br />
      <sub><b>16. Catalogue en ligne</b><br />Installation et mise à jour des questionnaires (<code>quizzes.json</code>)</sub>
    </td>
  </tr>
</table>

---

## Suivi des versions

| Version | `versionCode` | Date | Téléchargement | Nouveautés et évolutions |
| :---: | :---: | :---: | :---: | :--- |
| **1.1.2** | `101002` | 27/12/2026 | [APK v1.1.2](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.1.2/EnergetiQuiz-v1.1.2-release.apk) | **Agrandissement dynamique du lecteur vidéo** en pleine largeur pendant la lecture (ratio réel, hauteur plafonnée à la largeur en portrait, retour à la taille réduite en fin de vidéo tout en gardant la question accessible) ; **contrôle unifié du volume (`AudioManager`)** dans les lecteurs vidéo (inline/plein écran) et audio, synchronisé avec les boutons physiques, avec **plafond configurable** (`50 %` à `100 %` par pas de `5 %`, défaut `75 %`) dans *Mode kiosque* et bridage au lancement d'un média sans jamais augmenter un volume inférieur ; **délai système de mise en veille de l'écran** configurable (`10` à `30 min` par pas de `5 min`, en remplacement du maintien d'écran permanent) ; **refonte du panneau Administrateur** (mode dense par défaut avec descriptions `(i)` dépliables, barre d'accès rapide fixe adaptative, statuts catalogue et mise à jour APK à l'ouverture, délais d'inactivité Admin affinés à 1/2/5 min) ; **éléments masqués (`hidden`)** dans `quiz.json` et l'éditeur JSON ; **suivi des indices consultés** aux bilans et filtre *Indices* dans la correction animateur ; progressions de téléchargement et d'extraction harmonisées en `Mo`. |
| **1.1.1** | `101001` | 26/12/2026 | [APK v1.1.1](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.1.1/EnergetiQuiz-v1.1.1-release.apk) | **Correction après validation (4 modes)** avec réessais configurables (`1`, `2`, `3` ou `Illimité`), guidage partiel optionnel avant réessai sur questions complexes et suivi animateur des erreurs corrigées (badges aux bilans, pastille orange, filtre contextuel *Corrigées* et affichage des essais erronés) ; **navigation entre questions** selon 3 modes (*Ordre imposé*, *Passer et revenir* par défaut avec bouton « Plus tard » et pastilles cliquables, *Navigation libre*) avec conservation des brouillons ; **mode kiosque à 2 niveaux** (épinglage Android + *Device Owner* inviolable avec guide ADB intégré et suspension automatique pour imports/mises à jour) et maintien de l'écran allumé ; **formats médias étendus** (`.mkv`, `.mov`, `.m4v`, `.opus`, `.aac`) avec avertissements codecs dans l'éditeur JSON ; icône d'application recentrée et taille de l'APK release divisée par deux (~15,4 Mo). |
| **1.1.0** | `101000` | 26/12/2026 | [APK v1.1.0](https://github.com/serge-golovanow/EnergetiQuiz/releases/download/1.1.0/EnergetiQuiz-v1.1.0-release.apk) | Prise en charge complète des médias (vidéo, audio, PDF, GIF animés et sous-titres WebVTT avec mise en forme, réajustement sur 2 lignes, lecture/pause par appui simple et plein écran par double appui avec rotation), bibliothèque multi-packs unifiée avec catalogue en ligne (`quizzes.json`), téléchargements résumables avec suspension/suppression des fichiers temporaires et progression détaillée de l'extraction ZIP, thèmes clair (`#F7F7F7`) et sombre (`#080808`) persistés avec nouveau logo et écran de démarrage, ergonomie améliorée des questions « Relier les paires », et panneau administrateur enrichi (liste dépliable des parcours/thèmes par questionnaire, autorisation du thème sombre et de la taille de police, correction immédiate désactivée par défaut, PIN fixe et timer de retour sécurisé à l'accueil avec reprise des opérations en cours). |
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
| **1.0.1** | `100001` | - | *Archive interne* | Mise en place du type de question **« Relier les paires »** (`matching`), des pictogrammes *Dans l'exposition* / *Connaissances*, de l'import par QR code / URL / `.zip` / USB et de la réouverture du dernier bilan. |
| **1.0.0** | `1` | - | *Archive interne* | Version initiale : parcours et thèmes indépendants, QCM choix unique et multiple, zoom d'images, bilan pondéré pour animateurs, mode administrateur par PIN et questionnaire embarqué. |
