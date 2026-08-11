# Vyled — firmware

Binaires uniquement. **Le source n'est pas ici** et reste prive.

Ce depot existe pour une seule raison : servir deux fichiers statiques a
l'application Android, sans authentification et depuis n'importe ou.

## Contenu d'une release

| fichier | role |
|---|---|
| `manifest.json` | quelle version existe, pour quel produit, et ou la telecharger |
| `manifest.json.sig` | signature ECDSA P-256 / SHA-256 du manifeste |
| `<produit>-<version>.bin` | l'image, telle que flashee par OTA |

L'application verifie la signature **avant** de parser le manifeste, sur les
octets recus tels quels. Un manifeste non signe par la bonne cle est rejete.

## Lien permanent

L'application ne code aucun numero de version. Elle interroge :

    https://github.com/Vyrkem/Vyled-firmware/releases/latest/download/manifest.json

`releases/latest/download/` est une redirection permanente : publier une
nouvelle release suffit a la deployer.

## Le manifeste est indexe par produit

Rien dans une image ESP-IDF n'indique pour quel produit elle a ete compilee, et
la validation de l'OTA accepterait une image de quille sur une roue — donnant
une carte qui annonce le mauvais type et le mauvais nombre de LEDs. Pas un
plantage, donc aucun rollback : silencieusement fausse.

La correspondance `device_type` du manifeste est le seul garde-fou.

## Publication

Genere par `tools/release/fwrelease.py publish` depuis le depot source.
Rien ici n'est ecrit a la main.

---

Proprietaire — Cedric Cloutier-Morin / Vyros.tech
