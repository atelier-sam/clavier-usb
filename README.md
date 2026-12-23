# clavier-usb

**Un clavier (et une souris) pour un téléphone Android, par le simple câble USB — sans root, sans débogage, sans application à installer.**

Branche ton téléphone au Mac (ou à un PC Linux), et `clavier-usb` lui fait voir un **vrai clavier matériel**. Android l'enregistre comme un clavier externe à part entière : la frappe marche même sur l'écran de verrouillage. Pratique quand l'écran d'un téléphone est cassé ou absent.

Un seul fichier Python, une seule dépendance (libusb). Rien à compiler.

> *A USB keyboard & mouse for an Android phone over the plain USB cable — no root, no ADB, no app. The phone sees a genuine external hardware keyboard (it even works on the lock screen). Single-file Python, one dependency (libusb).*

## Comment ça marche

Le protocole **AOA (Android Open Accessory)**, présent dans Android depuis des années, permet à un hôte USB de s'annoncer comme un clavier/souris HID auprès du téléphone. C'est exactement ce que fait cet outil : aucun privilège spécial côté téléphone, aucun pilote côté ordinateur.

## Prérequis

- Python 3.8+
- libusb 1.0
  - macOS : `brew install libusb`
  - Debian/Ubuntu : `sudo apt install libusb-1.0-0`
- Un téléphone Android qui parle **AOA 2** (la quasi-totalité des téléphones modernes).

## Installation

```sh
git clone <ce-dépôt> clavier-usb
cd clavier-usb
chmod +x clavier-usb
./clavier-usb liste
```

(Optionnel) le mettre dans le PATH : `ln -s "$PWD/clavier-usb" ~/.local/bin/clavier-usb`.

## Usage

```sh
clavier-usb liste                      # tout ce qui est branché, et qui est « clavier-capable »
clavier-usb                            # choisit le seul téléphone branché, ouvre l'invite
clavier-usb --serie 29201FDH300B0Q     # choisir par numéro de série (sinon --appareil VID:PID)
clavier-usb etat                       # version du protocole AOA de l'appareil choisi

clavier-usb taper "mon texte"
clavier-usb touches ctrl+a =salut entree     # combinaisons, texte (=), touches nommées, attente (s0.5)
clavier-usb touches ?                  # liste des touches nommées
clavier-usb souris 120 -40 clic        # pointeur relatif puis clic (pour viser en aveugle)
```

L'invite interactive (`clavier-usb` sans verbe) : une ligne = du texte tapé tel quel ; une ligne commençant par `:` = des touches (`:entree`, `:ctrl+a =salut entree`) ; `:aide`, `:quitter`.

## Détection toutes marques

L'outil ne se fie pas à une liste de fabricants : il **sonde l'AOA sur chaque appareil branché** et retient ceux qui répondent. N'importe quelle marque de téléphone compatible est trouvée automatiquement. `clavier-usb liste` affiche « CLAVIER possible (AOA 2) » en face des appareils utilisables.

Essayé sur Pixel 7 Pro, OPPO Find X2 Lite et HONOR CRT-NX1.

## Limites

- Un téléphone trop ancien pour **AOA 2** ne peut pas recevoir de clavier HID.
- **Pas d'iPhone** (protocole différent).
- Les **symboles** supposent une disposition **QWERTY US** côté frappe (lettres et chiffres OK partout ; les accents ne sont pas gérés).
- Un Mac est toujours *hôte* USB : il ne peut pas se faire passer pour un clavier USB « autonome » qui s'énumère seul. AOA est l'astuce qui contourne ça. Pour un clavier matériel pur, il faut un microcontrôleur dédié (type Pi Pico).

## Usage prévu

Outil de **diagnostic et de test sur tes propres appareils**, ou sur des appareils que tu es **autorisé** à manipuler (atelier de réparation, banc de test). Ne t'en sers pas pour agir sur l'appareil de quelqu'un d'autre sans son accord.

## Licence

MIT — voir [LICENSE](LICENSE).
