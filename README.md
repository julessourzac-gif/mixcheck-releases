# MixCheck

**Validation de mix avant livraison** : clics, pops, thumps, silences sans ambiance, ronflette, crêtes et écrêtage, problèmes de phase, et conformité loudness / dynamique aux normes du streaming, du broadcast et des plateformes vidéo.

Dans cette version, l'interface (plugin et application) se concentre sur les **événements à écouter**. Les mesures de loudness, la conformité aux normes et la comparaison à une référence sont calculées par le même moteur, mais ne sont accessibles que par la **ligne de commande** : leurs onglets sont masqués.

Ce dépôt contient seulement les **versions publiées** (pas le code source) : voir *Télécharger* ci-dessous.

MixCheck existe sous trois formes, toutes construites sur le même moteur d'analyse :

| Forme | Usage |
|---|---|
| **Plugin** VST3 · AU · AAX · CLAP | Inséré sur le bus master du DAW : analyse pendant la lecture ou pendant l'export hors ligne. Les événements sont positionnés sur la timeline du DAW. |
| **Application** autonome (macOS, Windows) | Même interface que le plugin. Elle analyse un fichier audio, ou une entrée audio (carte son). |
| **`mixcheck-cli`** | Analyse en ligne de commande : événements, loudness, normes et référence, rapports JSON / HTML et code de sortie pour les scripts de livraison ou la CI. |

![Contrôle, thème sombre](docs/images/controle-sombre.png)

## Télécharger

👉 **[Dernière version](../../releases/latest)** (page *Releases*, à droite) : actuellement **0.2.6**.

| Système | Fichier | Contenu |
|---|---|---|
| macOS 10.15 (Catalina) ou plus récent, Apple Silicon et Intel | `MixCheck-<version>-macOS.dmg` | Application, plug-ins AU, VST3, CLAP et AAX (Pro Tools) |
| Windows | `MixCheck-<version>-Windows.zip` | Application, plug-ins VST3 et CLAP, outil en ligne de commande (pas encore publié pour la 0.2.x) |

Chaque version est accompagnée de l'empreinte **SHA-256** du DMG (fichier `.sha256`), pour vérifier que le téléchargement est intact. Cette vérification est facultative :
```bash
shasum -a 256 ~/Downloads/MixCheck-<version>-macOS.dmg
```

## Installer

### macOS
1. Ouvrez le DMG et glissez **MixCheck.app** dans **Applications**.
2. Double-cliquez sur **« Installer les plug-ins.command »** : il copie les plug-ins AU, VST3 et CLAP dans `~/Library/Audio/Plug-Ins`, et l'AAX dans `/Library/Application Support/Avid/Audio/Plug-Ins` (le mot de passe administrateur est demandé pour ce dossier).
3. Relancez le DAW. Les plug-ins se trouvent chez le fabricant **MixCheck**.

L'application et les plug-ins sont **signés et notarisés par Apple** : macOS les ouvre normalement, après un simple message de confirmation au premier lancement. L'AAX est en plus signé pour Pro Tools ; **aucun iLok n'est nécessaire**.

### Windows
1. Décompressez le zip.
2. Copiez **MixCheck.vst3** dans `C:\Program Files\Common Files\VST3` et **MixCheck.clap** dans `C:\Program Files\Common Files\CLAP`.
3. L'application autonome est **MixCheck.exe**.

## Bêta

Pendant la bêta, MixCheck est **gratuit et entièrement débloqué**, sans limite de temps, sans compte ni activation.

## Mises à jour

À partir de la version 0.2.2, au lancement, MixCheck vérifie s'il existe une version plus récente sur ce dépôt. Si c'est le cas, un bouton **« Mise à jour x.y.z »** apparaît en haut à droite. **Télécharger** ouvre la page de la version. **Ignorer cette version** masque le bouton jusqu'à la suivante. Vous pouvez désactiver cette vérification dans les **Réglages** (roue crantée), avec l'option **Vérifier les mises à jour au lancement**. Aucune donnée n'est envoyée : MixCheck lit seulement le numéro de la dernière version.

## L'interface

Pour l'instant, une seule page : **les événements à écouter**. Les onglets Loudness, Référence et Normes sont masqués dans cette version.

- Leur nombre par type, la timeline du fichier, **zoomable**, avec un bouton **lecture / stop**, des filtres par type (un clic sur un type n'affiche que celui-ci ; d'autres clics ajoutent ou retirent des types ; tout désélectionner réaffiche tout) et la liste (temps, type, canaux, valeur, durée, confiance).
- Sélectionner un événement l'écoute **de 1 s avant à 1 s après**, puis la lecture s'arrête seule.
- **Réglages** (roue crantée, en haut à droite) : activation et sensibilité de chaque détecteur, seuil true peak (0, -1, -2 ou -3 dBTP), **seuil d'affichage des défauts** (voir plus bas), analyse dans le DAW (seulement pendant la lecture, remise à zéro à chaque lecture) et **LINK DAW** (lien avec la timeline du DAW). **Analyse** applique les réglages au fichier affiché. **Français / English** (en haut à droite des Réglages) choisit la langue de l'interface, des exports et des marqueurs : le choix est enregistré et s'applique tout de suite (par défaut, la langue du système). **Vérifier les mises à jour au lancement** active ou coupe la notification de nouvelle version ; la **version installée** y est affichée.

- **Thème sombre ou clair** : bouton lune / soleil en haut à droite. Le choix est mémorisé ; au premier lancement, MixCheck suit le thème du système.
- **Export** (à droite de la ligne du fichier, à côté de **Analyse**) : CSV, marqueurs MIDI, Reaper ou Audacity, ou **Ouvrir dans iZotope RX**, en tête du menu (copie avec marqueurs ouverte dans RX, voir plus bas).
- **Mise à jour x.y.z** (en haut à droite) : apparaît quand une version plus récente est publiée (voir *Mises à jour*).
- **Pastille ambre** sur la roue crantée : le début de session du lien DAW n'est pas renseigné (voir *Lien avec le DAW*).
- Polices **Inter** et **JetBrains Mono**, embarquées.

![Contrôle, thème clair](docs/images/controle-clair.png)

![Réglages des détecteurs](docs/images/reglages.png)

## Ce que MixCheck vérifie

### Événements, dans l'interface et la ligne de commande

Les détecteurs s'activent dans les **Réglages** ; clics et pops, thumps et silences ont trois sensibilités (Basse, Moyenne, Haute).

**Défauts audio**
- **Clics** : impulsions de moins de 2 ms (coupe sans fondu, dépassement CPU, erreur numérique).
- **Pops** : discontinuités de 2 à 20 ms et sauts de niveau (DC).
- **Thumps** : bouffées graves isolées (chocs sur un pied de micro, plosives). Un kick régulier n'est pas signalé.
- **Écrêtage** : 3 échantillons consécutifs à pleine échelle, ou plus.
- **Plateaux** : mix écrêté puis baissé, qu'un simple crête-mètre ne voit pas.
- **Offset DC.**

**Silences sans ambiance** (dialogue)
- **Silence numérique** : le son tombe à zéro au milieu du programme, typiquement un trou de montage sans ambiance de comblement. Le silence de tête et de fin est normal et n'est pas signalé.
- **Trou d'ambiance** : le fond sonore chute nettement sous l'ambiance mesurée autour, sans aller jusqu'au zéro. Causes typiques : raccord sans ambiance, gate ou débruitage trop agressif.
- **Respiration coupée** : un raccord de montage tombe au milieu d'une respiration, qui démarre ou s'arrête net sur l'ambiance au lieu de monter et descendre progressivement. Seuls les souffles proches de la parole sont signalés.
- **Saut d'ambiance** : dans une pause, le fond change d'un coup (6 dB ou plus), typiquement au raccord entre deux prises. Le saut peut être caché sous un souffle ou un bruit bref.
- **Mot coupé** : un raccord tombe dans un mot, qui démarre ou s'arrête net sur l'ambiance, sans l'attaque ni la chute naturelles de la voix.

**Seuil d'affichage des défauts** (Réglages, « SEUIL ») : masque les défauts plus faibles qu'un niveau choisi (-70 à -30 dBFS), pour ne garder que ceux qui s'entendent. Il porte sur les clics, pops, thumps, respirations et mots coupés, ronflettes et tonalités, mesurés à leur propre niveau. Les autres défauts (écrêtage, true peak, phase, silences, trous et sauts d'ambiance, offset DC, coupures) restent toujours affichés. Le seuil s'applique tout de suite, sans nouvelle analyse, à la liste, à la timeline, aux marqueurs, aux exports et à la conformité ; le nombre de défauts masqués est indiqué. Par défaut : aucun seuil.

**Livraison TV** (contrôles courants des QC broadcast : EBU QC, Netflix, diffuseurs)
- **Ronflette** : raie stable à 50 ou 60 Hz, ou à leurs harmoniques (100, 150, 120, 180 Hz), pendant au moins 6 s, au-dessus de -80 dBFS. Une note de musique tenue n'est pas prise pour le secteur.
- **Tonalité / bip** : sinus pur tenu au moins 1 s au-dessus de 300 Hz (mire 1 kHz, 400 Hz, sifflement, larsen), ou **bip de synchro** (2-pop : 1 kHz pendant une image) isolé dans le silence.
- **Offset DC** : composante continue au-dessus de -40 dBFS pendant au moins 2 s, canal par canal.
- **Début / fin coupés** (fichiers) : le fichier commence ou finit en plein signal, sans silence ni fondu.

**Crêtes**
- Dépassements du seuil **true peak** (ITU-R BS.1770-4, suréchantillonnage ×4), réglable à 0, -1, -2 ou -3 dBTP.

### Mesures et conformité, en ligne de commande pour l'instant

Ces mesures figurent dans les rapports HTML et JSON de `mixcheck-cli`. Leurs onglets (Loudness, Référence, Normes) sont masqués dans l'interface de cette version.

**Crêtes** : true peak, crête échantillon, dépassements horodatés.

**Loudness et dynamique**
- Mesures EBU R128 : intégré (gating), momentary, short-term, Loudness Range (EBU Tech 3342).
- **Loudness dialogue** : loudness mesuré uniquement pendant la parole, comme le demandent Netflix et Disney+. La parole est repérée par un détecteur intégré ; le pourcentage de parole est indiqué.
- Niveau d'ambiance estimé, en dBFS.
- PLR, PSR médian, facteur de crête.

**Phase et stéréo**
- Corrélation globale et par bande (graves, médiums, aigus), et goniomètre.
- Compatibilité mono : perte de loudness en repli mono.
- Inversion de polarité, passages hors phase, retard entre L et R, balance, largeur.

**Normes** : chaque critère reçoit un statut PASS / WARN / FAIL, avec explication.
- Streaming : Spotify, Apple Music, YouTube, Tidal, Amazon Music, Deezer, SoundCloud, podcasts.
- Broadcast : EBU R128, R128 s1, ATSC A/85, ARIB TR-B32, OP-59.
- Vidéo : Netflix, Amazon Prime Video, Disney+.
- **Profils personnalisés** : créés depuis une référence (`--profile-from-reference`).

**Référence** (`-r`) : un master du commerce ou une version validée (WAV, AIFF, FLAC…) :
- comparaison des loudness, PLR, LRA et largeur stéréo ;
- **balance tonale à loudness égal**, par bandes de 1/3 d'octave ;
- création d'un profil de conformité à partir de la référence (`--profile-from-reference`).

## Exports

Bouton **Export**, à droite de la ligne du fichier :
- **Ouvrir dans iZotope RX** (en gras, en tête du menu) : copie du fichier avec marqueurs, ouverte dans RX, voir ci-dessous ;
- **Événements CSV** ;
- marqueurs pour le DAW : **Marqueurs MIDI** (Pro Tools, Logic, Cubase…), **Marqueurs Reaper** (CSV), **Labels Audacity**.

Les rapports **HTML** (lisible) et **JSON** (complet) sont produits par la ligne de commande (`--html`, `--json`).

### Ouvrir dans iZotope RX
En mode Fichier, **Export › Ouvrir dans iZotope RX** enregistre une **copie** du fichier avec un marqueur par événement, puis l'ouvre directement dans RX, sans fenêtre intermédiaire.

- **Événements marqués** : ceux des types que les filtres de la liste affichent (sans filtre, tous), au-dessus du seuil d'affichage.
- **Copie** : `nom-marqueurs.wav`, à côté du fichier analysé, qui reste intact. Une copie précédente du même nom est remplacée. Un fichier AIFF, FLAC ou MP3 est converti en WAV (24 bits, ou 32 bits flottants).
- **Marqueurs** : inscrits dans le WAV (chunks `cue` et `adtl`, lus par iZotope RX, WaveLab, Sound Forge, Audition) ; les défauts d'au moins 0,1 s deviennent des **régions**. Le nom du marqueur reprend la description de l'événement (« Clic (L) -8,6 dBFS »), en ASCII pour s'afficher partout.
- **Application** : MixCheck lance la version de RX la plus récente installée (macOS : `/Applications/iZotope RX … Audio Editor.app` ; Windows : `Program Files\iZotope\…`). Si RX est introuvable, MixCheck demande une fois de choisir l'application ; le choix est enregistré.
- Limite : WAV de moins de 4 Go (les fichiers RF64 ne sont pas pris en charge).

Dans RX, les marqueurs apparaissent sur la timeline et dans la fenêtre *Markers & Regions*. Si le fichier y est déjà ouvert, fermez-le d'abord pour relire les nouveaux marqueurs.

## Utilisation

### Dans le DAW
1. Insérez **MixCheck** en dernier sur le bus master.
2. Lancez la lecture, ou un **export hors ligne** : le plugin attend l'analyse, aucun échantillon n'est perdu.
3. La page liste les événements détectés, positionnés sur la timeline du DAW : **un double-clic sur un événement place la tête de lecture du DAW sur ce temps** (voir *Lien avec le DAW*).

Les résultats et les réglages sont enregistrés avec le projet.

### Application autonome
- **Live** analyse l'entrée audio choisie dans les options de l'application. Un **vumètre d'entrée** (crête par canal et loudness momentary) montre que le signal arrive.
- **Analyser la sortie du DAW** : le plus simple est le **plugin** inséré en dernier sur le bus master (les événements sont alors placés sur la timeline du DAW). Avec l'application, il faut une carte son virtuelle (BlackHole, Loopback…) : sortie du DAW vers ce périphérique, entrée de MixCheck sur ce même périphérique.
- L'entrée n'est jamais renvoyée vers la sortie : pas de larsen avec un micro. La sortie ne sert qu'à l'écoute du fichier.
- Au lancement, l'application s'ouvre sur l'onglet **Fichier, sans fichier chargé** : seuls les réglages (détecteurs, thème, langue) sont conservés d'une session à l'autre.

### Analyser un fichier (plugin ou application)
Choisissez **Fichier**, puis l'icône **dossier** (à gauche du nom du fichier), ou **glissez-déposez** un fichier audio n'importe où sur la fenêtre, quel que soit le mode affiché : un cadre « Déposez le fichier pour l'analyser » apparaît pendant le glisser.

En mode fichier, la page affiche la forme d'onde du fichier avec les événements :

- **Sélectionner un événement** (clic dans la liste, flèches du clavier, clic sur son marqueur) l'écoute **de 1 s avant son début à 1 s après sa fin**, puis la lecture s'arrête seule. L'extrait écouté est surligné sur la timeline.
- **Lecture / stop** : le bouton ▶ / ■, ou la barre d'espace. Un clic sur la forme d'onde lance la lecture depuis ce point.
- **Zoom** : molette ou pincement sur la forme d'onde (autour du pointeur), boutons **−**, **+** et **Tout**. Un double-clic sur un événement cadre son extrait. Au zoom fort, la forme d'onde est relue dans le fichier jusqu'à l'échantillon, ce qui rend visibles les clics les plus courts.
- **Se déplacer** : glisser la forme d'onde, Maj + molette, défilement horizontal du pavé tactile ou barre de défilement. En lecture, la vue suit la tête de lecture.
- **Forme d'onde / Spectrogramme** : deux boutons basculent l'affichage de la timeline (spectrogramme : fréquences en échelle logarithmique). La poignée sous la timeline règle sa hauteur : glisser pour la changer, double-clic pour revenir à la hauteur automatique. Les deux choix sont mémorisés.

Un double-clic sur un événement envoie aussi le DAW à cet endroit. Le début du fichier dans la session est pris dans son **horodatage BWF** (écrit par Pro Tools à chaque bounce) ; sans horodatage, le fichier est supposé commencer au début de la session, sinon réglez « Début du fichier » dans **LINK DAW**. Dans le DAW, le fichier ne remplace la sortie du plugin que pendant son écoute : dès qu'elle s'arrête, le mix repasse de lui-même.

![Contrôle : timeline zoomée sur un événement en cours d'écoute](docs/images/controle-zoom.png)

### Lien avec le DAW
Le bouton **LINK DAW**, dans les **Réglages** (roue crantée), ouvre les réglages du lien ; son état est affiché à côté (pastille verte : prêt). **Méthode** : *Automatique* (API de REAPER si elle est disponible, sinon MMC), *MMC* ou *Désactivé*.

| DAW | Fonctionnement | Réglage |
|---|---|---|
| **REAPER** (VST3, CLAP) | API de REAPER : la tête de lecture va exactement au temps | Aucun |
| **Pro Tools** | Commande MIDI Machine Control « Locate » sur le port MIDI virtuel « MixCheck » (ou un bus IAC) | Configuration › Périphériques › Machine Control › « MIDI Machine Control Remote (Slave) » coché, même ID que dans **LINK DAW** (127 par défaut), entrée « MixCheck ». Le port doit aussi être coché dans Configuration › MIDI › Périphériques d'entrée MIDI |
| **Logic Pro** | Idem | Réglages du projet › Synchronisation › MIDI › « Écouter l'entrée MMC », entrée « MixCheck » |
| **Cubase / Nuendo** | Idem | Transport › Configuration de la synchronisation du projet › « MMC Slave Active », entrée MMC « MixCheck » |
| Studio One, Ableton Live | Pas de MMC Locate : le temps est copié dans le presse-papiers | — |

- Le port virtuel « MixCheck » existe tant que MixCheck est ouvert (macOS, Linux). Sous Windows, il n'y a pas de port virtuel : créez-en un avec loopMIDI et choisissez-le dans **LINK DAW**.
- Le timecode envoyé tient compte du **début de session** (par exemple 01:00:00:00 dans Pro Tools) et de la **cadence** donnés par le DAW. Logic ne les transmet pas au plugin : réglez-les dans **LINK DAW** si la session ne démarre pas à 00:00:00:00.
- Le bouton **Tester** envoie le DAW au premier événement.

**Pro Tools : si la tête de lecture ne bouge pas**
1. **Début de session (cause la plus fréquente).** Pro Tools ne va pas avant le début de la session ; une pastille ambre sur la roue des Réglages signale qu'il n'est pas renseigné. L'application autonome ne connaît pas celui de Pro Tools : réglez « Début de session » (souvent 01:00:00:00 en TV) dans **LINK DAW**, ou analysez un bounce horodaté (BWF), qui donne seul la bonne position.
2. **Port MIDI.** Pro Tools ne voit un port créé après son lancement qu'à son redémarrage : ouvrez MixCheck avant Pro Tools, ou passez par le bus IAC (Configuration audio et MIDI › Studio MIDI › Gestionnaire IAC › « Le gestionnaire est en ligne ») et choisissez-le des deux côtés. Vérifiez qu'il est coché dans les périphériques d'entrée MIDI de Pro Tools.
3. **ID MMC.** Pro Tools ne répond qu'à son ID de Machine Control, ou à 127 (tous). En cas de doute, mettez le même ID des deux côtés.
4. **Cadence.** Sans information du DAW, MixCheck envoie du 25 i/s ; réglez « Cadence » si la session est en 23,976, 24 ou 29,97.

![LINK DAW](docs/images/lien-daw.png)

### Ligne de commande
`mixcheck-cli` est fourni avec le zip Windows, ou à compiler ; il n'est pas dans le DMG macOS.

```bash
mixcheck-cli mix.wav -p spotify,ebu-r128 -r reference.wav --html rapport.html --json rapport.json --midi marqueurs.mid
```
```bash
mixcheck-cli mix.wav --wav-markers mix-marqueurs.wav --marker-types click,pop,clipping
```
```bash
mixcheck-cli mix.wav --min-level -50 --csv evenements.csv
```
```bash
mixcheck-cli --list-profiles
```
Codes de sortie : `0` conforme ou avertissements, `2` non conforme (selon le premier profil), `1` erreur.

## Limites connues
- **Loudness dialogue** : c'est une approximation de Dolby Dialogue Intelligence, l'outil propriétaire utilisé par Netflix et Disney+. Sur nos tests de parole française synthétique, l'écart est de 0,1 à 0,8 LU. Le chant peut être compté comme parole, et une voix très traitée ou noyée peut être sous-détectée.
- **Langue** : les noms des paramètres vus par le DAW (automation) prennent la langue choisie au chargement du plugin ; après un changement, ils suivent au prochain chargement. La ligne de commande, ses rapports et les messages des normes restent en français.
- Les détecteurs de défauts sont des **heuristiques**. Chaque événement porte un indice de confiance et doit être confirmé à l'écoute. Trois réglages de sensibilité existent : Basse, Moyenne, Haute.
- **Windows** : pas encore de zip publié pour la 0.2.x.
- Les valeurs des normes évoluent. Vérifiez le cahier des charges de votre diffuseur. Les profils intégrés indiquent leur source et leur date.

## Signaler un problème

Ouvrez une [issue](../../issues) en indiquant :
- la version de MixCheck (dans les Réglages : « Version installée ») ;
- le système (macOS ou Windows et sa version), le DAW, ou l'application autonome ;
- ce que vous avez fait, ce que vous attendiez et ce qui s'est passé ;
- si possible, une capture d'écran ou un court extrait audio.
