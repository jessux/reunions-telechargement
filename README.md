# Réunions : téléchargement

Application Windows qui enregistre une réunion, la transcrit en français et la résume, sur votre PC.

**[Télécharger la dernière version](../../releases/latest)** : fichier `Reunions-x.y.z.msi`, pour Windows 10 et 11, sans droits administrateur.

- Présentation : https://jessux.github.io/reunions/
- Ce dépôt ne contient que les installateurs. L'application y cherche ses mises à jour.
- Le programme n'est pas signé : Windows peut afficher « Windows a protégé votre ordinateur ».
- Prévenez les participants et obtenez leur accord avant d'enregistrer.

## Composants inclus

| Composant | Licence |
|---|---|
| NVIDIA Parakeet TDT 0.6B v3, Canary 180M Flash, TitaNet Small (convertis pour sherpa-onnx) | CC BY 4.0 |
| pyannote segmentation 3.0 | MIT |
| sherpa-onnx | Apache 2.0 |
| PyAV | BSD 3 clauses |
| FFmpeg, avec x264 et x265 | GPL |
| pystray | LGPL 3 |
| SoundCard, NumPy | BSD 3 clauses |
| Pillow | MIT-CMU |

Sources de FFmpeg, x264 et x265 : [constructions de PyAV](https://github.com/PyAV-Org/pyav-ffmpeg) et [FFmpeg](https://ffmpeg.org/download.html). Une question : ouvrir une [demande](../../issues).
