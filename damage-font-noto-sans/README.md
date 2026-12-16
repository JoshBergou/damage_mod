# noto-sans-damage (dossier `damage-font-noto-sans`)

Mod de police de dégâts pour [Ragnarok Offline](https://github.com/Flux159/ragnarokoffline.app) :
les chiffres de dégâts défilants sont remplacés par une version haute résolution en
**Noto Sans**, contour **medium**, sprites **BGRA32**.

## Installation

1. Télécharge (ou clone) ce dépôt.
2. Copie le dossier `damage-font-noto-sans` dans le dossier des mods de l'application :

   | Plateforme | Chemin |
   |---|---|
   | macOS | `~/Library/Application Support/Ragnarok Offline/state/mods` |
   | Windows | `%APPDATA%\Ragnarok Offline\state\mods` |
   | Linux | `~/.local/share/Ragnarok Offline/state/mods` |

3. Redémarre l'application, puis active le mod dans **Settings → Mods**
   (il est `off` par défaut ; passer un autre mod du même type `skin` on le désactive).
4. Frappe un monstre : les nouveaux chiffres apparaissent. Si rien ne change,
   c'est le cache de fichiers du client : il est vidé automatiquement quand le
   mod s'active, mais un redémarrage complet du client règle les cas tenaces.

## Ce que le mod remplace

L'app sert les fichiers d'un mod **devant les GRF**, donc sans rien repacker.
Le client (roBrowserLegacy) demande ces fichiers :

| Fichier du mod | Fichier demandé par le client | Rôle |
|---|---|---|
| `data/sprite/effect/숫자.spr` | `data/sprite/ÀÌÆÑÆ®/¼ýÀÚ.spr` | les chiffres 0–9 des dégâts |
| `data/sprite/effect/숫자.act` | `data/sprite/ÀÌÆÑÆ®/¼ýÀÚ.act` | leur animation |
| `data/sprite/effect/darkbreath.spr` | `data/sprite/ÀÌÆÑÆ®/darkbreath.spr` | effet lié aux dégâts (EF_DARKBREATH), version haute résolution |
| `data/sprite/effect/darkbreath.act` | `data/sprite/ÀÌÆÑÆ®/darkbreath.act` | son animation |

Le dossier s'écrit en ASCII (`sprite/effect`) et le nom de fichier en coréen
(`숫자`) : l'application traduit l'alias `sprite/effect` vers le dossier coréen du
client et met chaque syllabe coréenne dans l'orthographe CP949 qu'il demande,
donc aucun nom « mojibake » ne voyage dans git ou dans un zip.

Miss / Guard / Crit (les textes `msg.spr`, `bluemsg.spr`) ne sont pas remplacés :
ce mod ne change que la police des nombres.

## Compatibilité

- App `>= 1.4.0` (traduction des noms coréens dans `data/`).
- Format BGRA32 : si un très ancien client crashait sur ce format, il faudrait
  reconvertir en Indexed8 — roBrowserLegacy, le client de l'app, le lit.
- `era: any` (pre-renewal et renewal).

## Crédits

- Portage des polices vers les sprites Ragnarok Online : **eleriaqueen** —
  [eleriaqueen/rag-highres-scrolling-dmg-sprites](https://github.com/eleriaqueen/rag-highres-scrolling-dmg-sprites).
- Police [Noto Sans](https://fonts.google.com/noto) (SIL Open Font License).
