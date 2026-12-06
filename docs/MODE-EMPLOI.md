# πTToresQ — mode d'emploi

*Version 1.0.0 · Akai Force (Gen1) et MPC · décembre 2026*

πTToresQ est une boîte à rythmes à **8 voix** accompagnée de son **séquenceur de motifs**. Il lit les kits
**Patternarium** (`.mtpreset`) avec leurs sons **et** leurs motifs, et les restitue fidèlement.

Chaque voix associe un oscillateur (synthèse ou table d'ondes) à un bruit filtré, avec modulation de
hauteur, enveloppes, distorsion, EQ, niveau et panoramique. Une réverbération et un delay communs complètent le tout.

**250 kits Patternarium** sont intégrés au menu PRESET de la Force, chacun avec ses douze motifs.

## Sommaire

1. [Premiers pas](#1-premiers-pas)
2. [Les couleurs de l'interface](#2-les-couleurs-de-linterface)
3. [BANK — motifs, chaînes et tempo](#3-bank--motifs-chaînes-et-tempo)
4. [PATTERN — écrire les pas](#4-pattern--écrire-les-pas)
5. [TONE — la source de la voix](#5-tone--la-source-de-la-voix)
6. [NOISE — le bruit](#6-noise--le-bruit)
7. [CHARACTER — couleur, niveau, vélocité](#7-character--couleur-niveau-vélocité)
8. [EFFECTS — réverbération et delay](#8-effects--réverbération-et-delay)
9. [MIXER — la table de mixage](#9-mixer--la-table-de-mixage)
10. [Q-Links](#10-q-links)
11. [Presets, kits et projets](#11-presets-kits-et-projets)
12. [Bon à savoir](#12-bon-à-savoir)

## 1. Premiers pas

1. Copiez le dossier **`Timo - VST - πTToresQ`** dans **`VST2 Plugins`** à la racine d'un disque de la Force
   (mémoire interne : `/sdcard/VST2 Plugins`), puis redémarrez MPC.
2. Créez une piste **Plugin** et choisissez **πTToresQ**. Le premier kit se charge.
3. Ouvrez le menu **PRESET** pour parcourir les 250 kits, puis lancez la lecture (**PLAY**) : le motif du kit joue,
   calé sur le tempo de la Force.
4. Changez de motif dans **BANK**, modifiez les pas dans **PATTERN**, sculptez les sons dans **TONE**, **NOISE**
   et **CHARACTER**, mixez dans **MIXER**.

Les huit voix répondent aussi aux notes MIDI **36 à 43** (A01 à A08) : vous pouvez les jouer aux pads ou depuis
le séquenceur de la Force en plus du séquenceur intégré.

Les onglets se trouvent en bas de l'écran : BANK, PATTERN, MIXER, TONE, NOISE, puis **>** pour CHARACTER et EFFECTS.

![PRESET](images/preset-menu.png)

## 2. Les couleurs de l'interface

Chaque voix a sa couleur, reprise sur les pads de toutes les pages, dans la grille du motif et dans les tranches du
MIXER. Le pad de la voix choisie est allumé dans sa couleur.

Les pads affichent le **nom court du son**, tiré du kit (« BD 2 », « SYNTH 3 », « CH 7 »…). Quand le son n'a pas de
type, ou après **RAND VOICE** (le son a changé), le pad affiche simplement sa place : A01 à A08.

Les boutons sont regroupés par familles, reconnaissables à leur liseré :

| Liseré | Famille | Exemples |
|---|---|---|
| Bleu | Mode, choix d'une valeur | TRIG / ACCENT / FILL / SELECT, SOURCE, SOUND · A / B, PITCH MODE, FILTER MODE |
| Vert-de-gris | Lecture | PLAYHEAD, TRIGGER, ON des effets, chaînage « > » |
| Blanc cassé / rouge | Mute / solo | MUTE / SOLO, M / S : contour au repos, plein de leur couleur quand ils sont actifs |
| Gris | Actions | COPY / PASTE / CLEAR (PAT, TRK), CLEAR STEP, IMPORT KIT, ALTER, RAND VOICE |
| Or mat | Motif choisi, MASTER | |

Un bouton **actif s'allume** dans la couleur de sa famille. Les sélecteurs (PITCH MODE, FILTER MODE…)
ouvrent un petit panneau : touchez une option, ou **CLOSE** pour fermer sans rien changer.

## 3. BANK — motifs, chaînes et tempo

![BANK](images/bank.png)

Un kit contient **douze motifs, A à L**, de 16 pas maximum.

- **Choisir un motif** : touchez-le ; il s'allume en or. Pendant la lecture, le nouveau motif démarre **à la fin du
  motif en cours**. Le motif qui joue porte un anneau doré.
- **Chaîner** : le petit bouton **>** d'un motif l'enchaîne au suivant (allumé = chaîné). A > B > C joue A, puis B,
  puis C, puis recommence.
- **LENGTH** : longueur du motif choisi, de 1 à 16 pas.
- **STEP RATE** : durée d'un pas (1/8, 1/8T, 1/16, 1/16T, 1/32).
- **SWING** : retarde un pas sur deux.
- **FILL RATE** : vitesse des roulements (pas marqués FILL), de ×2 à ×8.
- **MASTER** : volume général du kit.
- La ligne sous les potentiomètres signale le motif en attente (« NEXT : B ») et la chaîne en cours (« CHAIN A>D »).
- **COPY PAT / PASTE PAT / CLEAR PAT** : copie, colle ou efface le motif choisi.

### Importer un kit Patternarium

![IMPORT KIT](images/import-kit.png)

**IMPORT KIT** ouvre le navigateur sur les kits **Patternarium** (fichiers **`.mtpreset`**). **USER / SD** et
**DRIVES** choisissent le support, **UP** remonte d'un dossier, **PREVIOUS / NEXT** changent de page, **CLOSE**
ferme. Toucher un fichier charge **les huit sons et les douze motifs**. Les envois vers les effets sont mis à zéro :
le kit sonne d'abord tel qu'il a été conçu. La ligne d'état indique le résultat, ou pourquoi un fichier est refusé
(un fichier refusé ne change rien).

## 4. PATTERN — écrire les pas

![PATTERN](images/pattern.png)

**En haut, la grille** montre les huit pistes du motif choisi, chacune dans sa couleur, **dans l'ordre où elles
jouent** :

- case colorée = coup ; **trait clair en haut** = accent ; **deux points ambrés** = roulement (FILL) ;
- case atténuée = au-delà de la longueur de la piste ;
- **liseré anthracite** sur une case = pas en cours de lecture (chaque piste a sa propre tête de lecture) ;
- une piste réglée avec **ROTATE** apparaît décalée, et avec **AUTO ROT** elle tourne d'un cran à chaque tour.

![PATTERN — lecture](images/pattern-playing.png)

Pendant la lecture, le liseré anthracite avance dans la grille et sur la rangée des 16 pas de la piste sélectionnée.

Touchez **A01 à A08** pour choisir la piste à éditer.

**Les 16 grands pas** montrent la piste choisie telle qu'elle est écrite (sans rotation) et l'éditent selon le mode
allumé :

- **TRIG** : pose ou retire un coup ;
- **ACCENT** : pose ou retire un accent (vélocité 127 au lieu de 64) ;
- **FILL** : pose ou retire un roulement (plusieurs coups rapides, au rythme de FILL RATE) ;
- **SELECT** : choisit un pas pour régler ses propres valeurs (voir plus bas), sans l'allumer ni l'éteindre.

Un accent ou un roulement posé sur un pas vide y met aussi un coup.

### Réglages de la piste

En TRIG, ACCENT et FILL, la rangée de potards règle la piste choisie. Chaque piste peut avoir sa propre longueur
et sa propre vitesse : c'est ainsi qu'on obtient des polyrythmies.

- **LENGTH** : PAT (longueur du motif) ou 1 à 16 pas.
- **DIVISION** : PAT (STEP RATE du kit, affiché « PAT 1/16 »), 1/32 … 1/4, triolets, ou **1 BAR / n** (n pas répartis sur une mesure,
  sans swing).
- **ROTATE** : décale le point de départ de la piste.
- **AUTO ROT** : ajoute une rotation à chaque tour de la piste (« +2 / LP » = deux crans de plus par tour).
- **SHIFT** : avance ou retarde toute la piste, de ±50 % d'un pas.
- **VELOCITY** : volume de frappe de toute la piste, de 0 à 100 %.
- **PROBABILITY** : chance que chaque coup de la piste joue, de 0 à 100 %.
- **HUMANIZE** : petites variations de vélocité (jusqu'à ±25 %) et de placement (jusqu'à ±10 % d'un pas).

**PLAYHEAD** ouvre la liste des sens de lecture ; le sens choisi s'affiche à côté :

![PLAYHEAD](images/playhead.png)

- **FWD** : en avant ;
- **REV** : en arrière ;
- **PEND1** : aller-retour, sans répéter les extrémités ;
- **PEND2** : aller-retour, en les répétant ;
- **URN** : chaque pas une fois par tour, dans un ordre tiré au hasard.

**COPY TRK / PASTE TRK / CLEAR TRK** copient, collent ou effacent la piste (pas, réglages de la piste et réglages
des pas). **MUTE / SOLO**, dans l'angle en bas à droite, coupent ou isolent la piste.

### Réglages d'un pas (SELECT)

![PATTERN — SELECT](images/pattern-select.png)

Allumez **SELECT**, puis touchez un grand pas : il est entouré d'or, dans les grands pas et dans la grille. La rangée
de potards (et les Q-Links) règle alors **ce pas** :

- **STEP** : le pas choisi et sa piste (« 8 · A01 ») ; tournez pour passer d'un pas à l'autre ;
- **VELOCITY** : AUTO (64, ou 127 avec un accent) ou une valeur de 1 à 127 ;
- **PROBABILITY** : chance que ce pas joue ;
- **NUDGE** : avance ou retarde ce seul pas, de ±50 % d'un pas ;
- **CONDITION** : ALWAYS (toujours), **A:B** (joue au tour A d'un cycle de B tours : 1:2 un tour sur deux, 2:4 au
  deuxième tour sur quatre…), **1ST** (seulement au premier tour), **NOT 1ST** (jamais au premier tour).

Un **coin or** marque les grands pas qui ont des réglages propres, et, sur le pas choisi, les potards dont la valeur a
été changée. **CLEAR STEP**, au milieu de la rangée du bas, remet le pas choisi à ses valeurs par défaut. Revenez en TRIG pour
écrire des coups ; pour un roulement, utilisez FILL.

## 5. TONE — la source de la voix

Le bouton **SOURCE** affiche la source de la voix sélectionnée, **SYNTH** ou **WAVETABLE** ; chaque appui passe
de l'une à l'autre. Chaque voix fait son propre choix. La
partie droite (enveloppe et hauteur) est commune aux deux sources.

### SYNTH

![TONE — SYNTH](images/tone-synth.png)

- **FREQUENCY** : hauteur de l'oscillateur.
- **WAVE MORPH** : passe du sinus au triangle puis à la dent de scie.
- **AMP ATTACK / AMP DECAY** : montée et chute du volume. Le DECAY affiché est le temps pour descendre de 60 dB.
- **PITCH MODE** : comment la hauteur bouge :
  - **DECAY** : glissement qui retombe (kicks, toms) ;
  - **SINE** : vibrato ;
  - **NOISE** : hauteur aléatoire, tirée RATE fois par seconde.
- **PITCH AMOUNT** : ampleur du mouvement, en demi-tons, vers le haut ou vers le bas.
- **PITCH TIME / RATE** : durée du glissement (DECAY) ou vitesse (SINE, NOISE).
- **PITCH VELOCITY** : plus la note est frappée fort, plus le mouvement de hauteur est ample.

![PITCH MODE](images/pitch-mode.png)

### WAVETABLE

![TONE — WAVETABLE](images/tone-wavetable.png)

![TABLE](images/wavetable-table.png)

- **TABLE** : PWM, HARMONICS, FORMANT, SYNC, FOLD, CRUSH, FM ou NOISE (16 formes d'onde par table).
- **POS** : position de départ dans la table ; l'écran montre la forme d'onde.
- **END** : position d'arrivée.
- **SCAN TIME** : durée du parcours de POS à END (1 à 10 000 ms), relancé à chaque coup.
- **SCAN** : ONE (aller simple), LOOP (recommence) ou PING-PONG (aller-retour).

Pour un timbre fixe, réglez END sur la valeur de POS.

### Explorer

En bas de chaque page de son :

- **MUTE / SOLO** de la voix choisie, et **TRIGGER** pour l'écouter ;
- **SOUND · A / B** : chaque voix a deux sons complets ; le bouton affiche celui en cours, chaque appui passe à l'autre ;
- **ALTER** : légère variation du son ;
- **RAND VOICE** : un tout nouveau son.

Ces commandes ne touchent ni au niveau, ni au panoramique, ni aux envois, ni aux effets.

## 6. NOISE — le bruit

![NOISE](images/noise.png)

- **NOISE MIX** : part du bruit par rapport à l'oscillateur. À 50 %, les deux sont à plein niveau.
- **FILTER MODE** : LP, BP ou HP.
- **CUTOFF / RESONANCE** : fréquence et résonance du filtre (Q de 0,1 à 10 000).
- **NOISE ATTACK / NOISE DECAY** : enveloppe du bruit.
- **NOISE ENVELOPE** :
  - **EXP** : chute naturelle ;
  - **LINEAR** : chute droite ;
  - **MOD** : rafales répétées pendant l'attaque, idéal pour les claps.
- **STEREO NOISE** : bruits différents à gauche et à droite (le bouton s'allume quand il est actif).

![FILTER MODE](images/filter-mode.png) ![NOISE ENVELOPE](images/noise-envelope.png)

## 7. CHARACTER — couleur, niveau, vélocité

![CHARACTER](images/character.png)

- **DRIVE** : distorsion, de 0 à 100 %.
- **EQ FREQUENCY / EQ GAIN** : une bande d'égalisation (±40 dB).
- **LEVEL** : niveau de la voix, de −inf à +10 dB (aussi réglable au MIXER).
- **OSC VELOCITY / NOISE VELOCITY** : sensibilité de l'oscillateur et du bruit à la force de frappe.
- **PAN** : panoramique.
- **CHOKE GROUP** : les voix d'un même groupe se coupent mutuellement (charleston ouvert / fermé).

![CHOKE GROUP](images/choke-group.png)

## 8. EFFECTS — réverbération et delay

![EFFECTS](images/effects.png)

Les huit voix partagent une **réverbération** (Tidal Verb) et un **delay** (Dub Station). Chaque voix y envoie plus
ou moins de signal avec ses boutons **REV** et **DEL** du MIXER ; le niveau de retour de chaque effet se règle aussi
au MIXER.

**Réverbération**

- **TYPE** (champ « TYPE · HALL » à côté du titre) : ROOM, HALL, SPRING, PLATE, MODULATED, REVERSE, HALO, HALO+, ABYSS, CASCADE.
- **DECAY** : longueur de la queue.
- **LIVELINESS** : mouvement de la queue.
- **WARMTH** : chaleur de la queue.
- **ON** : allume ou éteint l'effet.

![REVERB TYPE](images/reverb-type.png)

**Delay**

- **TIME · SYNC / FREE** : temps calé sur le tempo ou libre ; chaque appui passe de l'un à l'autre.
- **TIME** : en SYNC, de 1/16 à 1 mesure (D = pointé) ; en FREE, de 10 à 2 000 ms.
- **FEEDBACK** : nombre de répétitions, jusqu'à 120 % pour l'auto-oscillation dub.
- **FILTER LP / HP** : passe-bas (LP) vers la gauche, passe-haut (HP) vers la droite, en % ; OFF au centre.
- **ON** : allume ou éteint l'effet.

En mode SYNC, TIME parcourt les divisions du tempo. En mode FREE, il règle l’intervalle en millisecondes. DELAY REPEATS montre les échos sur une échelle linéaire fixe et REVERB TAIL montre la décroissance selon le type de reverb.

![DELAY · SYNC](images/effects-sync.png)

## 9. MIXER — la table de mixage

![MIXER](images/mixer.png)

Une tranche par voix, sous son pad :

- **REV / DEL** : envois vers la réverbération et le delay ;
- **PAN** : curseur pointillé ; la petite pointe montre la position ;
- **vumètre** segmenté, dans la couleur de la voix : ce que la voix envoie dans la sortie ;
- **fader** fin à poignée, en dessous : niveau (LEVEL), valeur en dB dessous ;
- **M / S** : mute (blanc) et solo (rouge), pleins quand ils sont actifs (plusieurs solos possibles ; le mute l'emporte).

À droite, **DELAY** et **REVERB** règlent le niveau de retour des effets, et **MASTER** le volume général : grand
vumètre stéréo en haut, fader en bas.

## 10. Q-Links

Les encodeurs de la Force suivent l'onglet affiché, de gauche à droite :

| Onglet | Encodeurs |
|---|---|
| BANK | Length · Step Rate · Swing · Fill Rate · Master |
| PATTERN | Length · Division · Rotate · Auto Rot · Shift · Velocity · Probability · Humanize (piste choisie) |
| PATTERN · SELECT | Step · Velocity · Probability · Nudge · Condition (pas choisi) |
| TONE · SYNTH | Frequency · Wave Morph · Amp Attack · Amp Decay · Pitch Amount · Pitch Time / Rate · Pitch Velocity |
| TONE · WAVETABLE | Frequency · Pos · End · Scan Time · Amp Attack · Amp Decay · Pitch Amount · Pitch Time / Rate (Pitch Velocity en 9e) |
| NOISE | Noise Mix · Cutoff · Resonance · Noise Attack · Noise Decay |
| CHARACTER | Drive · EQ Frequency · EQ Gain · Level · Osc Velocity · Noise Velocity · Pan |
| EFFECTS | Decay · Liveliness · Warmth · — · Time · Feedback · Filter |
| MIXER · A · Tranche | Level · Pan · Rev Send · Del Send · — · Mute · Solo · — |
| MIXER · A · Console | Level A01 à A08 |
| MIXER · B | Delay Return · Reverb Return · Master |

TONE, NOISE et CHARACTER suivent la voix choisie.

Dans le mixeur, toucher une tranche de voix rappelle ses affectations. Toucher DELAY, REVERB ou MASTER affiche les huit volumes en banque A. Mute et Solo ont deux crans, OFF et ON. Touchez un potentiomètre puis tournez la grosse molette pour régler sa valeur.

## 11. Presets, kits et projets

- **Menu PRESET** : 250 kits Patternarium (génération G29), avec leurs douze motifs.
- **Enregistrer un preset** avec le menu de la Force : sons A et B des huit voix, motifs, réglages des pistes, envois
  et effets.
- **Projet** : tout est enregistré avec le projet et retrouvé à sa réouverture.
- **IMPORT KIT** (BANK) : charge n'importe quel kit Patternarium (`.mtpreset`).

## 12. Bon à savoir

- **Lecture** : le séquenceur suit le transport de la Force. Coups à vélocité 64, 127 avec un accent, sauf
  réglages de vélocité de la piste ou du pas. Les tirages de PROBABILITY et HUMANIZE se répètent à l'identique
  d'une lecture à l'autre.
- **Niveau de sortie** : πTToresQ sort 15 dB sous le niveau de référence des kits, pour que les kits très chargés ne saturent
  jamais. Montez le volume de la piste sur la Force si besoin.
- **Pas de lecture de samples** : depuis la version 0.2.3, πTToresQ se concentre sur la synthèse (l'onglet TONE
  s'ouvre ainsi beaucoup plus vite). Pour jouer des samples, utilisez πToniC ou les pads de la Force.
- **Gen2** (MPC ARM64) : le plugin est fourni, mais n'a pas encore été essayé sur ces appareils.
- **πTToresQ est un instrument indépendant.** Il ne contient aucun code, son ni preset d'un autre logiciel. Les kits
  intégrés viennent de [Patternarium](https://soniccharge.com/patternarium), dont Sonic Charge place les motifs dans le
  domaine public. Patternarium et Sonic Charge sont des marques de Sonic Charge ; πTToresQ n'est ni affilié, ni
  approuvé, ni soutenu par Sonic Charge.
- **Licence** : PolyForm Noncommercial 1.0.0. Usage, étude, modification et partage libres hors usage commercial ;
  la vente est interdite. Détails : fichiers `LICENSE` et `THIRD-PARTY.md`.
