# πTToresQ MPC

[English](README.md)

![πTToresQ — boîte à rythmes huit voix et séquenceur de motifs](docs/images/cover-fr.png)

**Une boîte à rythmes huit voix avec séquenceur de motifs intégré, pour Akai Force et MPC.** Chaque voix associe un oscillateur de synthèse ou une table d’ondes à un bruit filtré. Elle dispose de ses propres enveloppes, d’une modulation de hauteur, d’un drive, d’un égaliseur et d’envois vers la reverb et le delay.

Le menu PRESET contient **250 kits [Patternarium](https://soniccharge.com/patternarium)** avec leurs douze motifs. **IMPORT KIT** charge les sons et les motifs des kits `.mtpreset`.

## Télécharger et installer

[Release 1.1.1](https://github.com/timomacquis/piTToresQ-MPC/releases/tag/v1.1.1) · [ZIP Gen1 et Gen2](https://github.com/timomacquis/piTToresQ-MPC/releases/download/v1.1.1/piTToresQ-1.1.1-mpc-sdk.zip)

Décompressez l’archive, copiez le dossier **`Timo - VST - πTToresQ`** dans **`VST2 Plugins`** à la racine d’un support, puis relancez MPC. Le paquet contient les deux binaires ARM32 et ARM64. La version Gen1 a été installée sur Force. La version Gen2 a été compilée et reste à tester sur appareil.

[Mode d’emploi FR](docs/MODE-EMPLOI.md) ([PDF](docs/manuals/1.1.1/piTToresQ-1.1.1-Mode-emploi-FR.pdf)) · [User manual EN](docs/MANUAL.md) ([PDF](docs/manuals/1.1.1/piTToresQ-1.1.1-User-manual-EN.pdf)) · [Installation](docs/INSTALLATION.md) · [Notes de version](docs/RELEASE-NOTES.md)

## Jouer

- **BANK** gère les douze motifs A–L, les chaînes, le swing et l’import de kits.
- **PATTERN** édite les coups, accents et roulements, avec longueur, division et sens de lecture par piste. SELECT donne accès aux réglages de chaque pas.
- **MIXER** regroupe les huit tranches et les retours stéréo. Les Q‑Links suivent la sélection de tranche.
- **TONE, NOISE, CHARACTER** modèlent les voix. **EFFECTS** règle la reverb Tidal Verb et le delay Dub Station.

## Licence

Le plugin est distribué sous [PolyForm Noncommercial 1.0.0](LICENSE). Ce dépôt contient le binaire, les manuels et les licences. Les composants tiers conservent leurs licences respectives. [Attributions](THIRD-PARTY.md).
