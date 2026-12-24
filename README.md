**Odji OS v1.295.0**: a test build of an operating system written from scratch in Rust.

**Download:** `odji-v1.295.0.7z` (41 MB, holds the ISO) or `odji-v1.295.0.iso` (300 MB). The SHA-256 sums are in `SHA256SUMS.txt`.

**Make a bootable USB stick on Windows:** download `OdjiStick.exe`, unpack the `.7z` in the same folder, then run `OdjiStick.exe`. It finds the ISO by itself; choose the stick, then click Write. **Everything on the stick is erased.** Windows may warn that the program is unknown: it is not signed yet.

**Start it:** UEFI x86-64 only.
- In QEMU, use OVMF.
- On a PC, write the ISO to a USB stick and boot from it.

**Full guide** (USB stick, PC settings, commands, sending a diagnostic): [GUIDE.md](https://github.com/zasami/Odji-os/blob/main/GUIDE.md)

**What is new:**
- Words, Xcells, Slides, Mails
- Vectra (vector drawing)
- "Encrypt my files" (Settings › Accounts)

**Be careful:** this is test software. It has been tried in virtual machines only, never on a real computer. Do not use it on a disk holding files you need.

---

**Odji OS v1.295.0** : une version de test d'un système d'exploitation écrit de zéro en Rust.

**Télécharger :** `odji-v1.295.0.7z` (41 Mo, contient l'ISO) ou `odji-v1.295.0.iso` (300 Mo). Les sommes SHA-256 sont dans `SHA256SUMS.txt`.

**Faire une clé USB de démarrage sous Windows :** télécharge `OdjiStick.exe`, décompresse le `.7z` dans le même dossier, puis lance `OdjiStick.exe`. Il trouve l'ISO tout seul ; choisis la clé, puis clique sur Écrire. **Tout ce qui est sur la clé est effacé.** Windows peut avertir que le programme est inconnu : il n'est pas encore signé.

**Le démarrer :** UEFI x86-64 seulement.
- Dans QEMU, avec OVMF.
- Sur un PC, écrire l'ISO sur une clé USB et démarrer dessus.

**Guide complet** (clé USB, réglages du PC, commandes, envoi du diagnostic) : [GUIDE.fr.md](https://github.com/zasami/Odji-os/blob/main/GUIDE.fr.md)

**Nouveau :**
- Words, Xcells, Slides, Mails
- Vectra (dessin vectoriel)
- « Encrypt my files » (Réglages › Comptes)

**Attention :** c'est un logiciel de test. Il a été essayé seulement dans des machines virtuelles, jamais sur un vrai ordinateur. Ne l'utilise pas sur un disque qui contient des fichiers importants.
