# Essayer Odji OS sur un vrai PC et envoyer un diagnostic

Ce guide explique comment fabriquer la clé USB, régler le PC, démarrer Odji, taper les commandes utiles et envoyer le
rapport de diagnostic. C'est grâce à ces rapports que les pilotes (Wi-Fi, son, écran tactile, carte graphique...) sont
écrits et corrigés.

> Odji OS est un logiciel de test. Il démarre depuis la clé USB et n'installe rien sur le PC tant qu'on ne le demande pas.
> Pour un premier essai, n'ouvre pas les partitions du disque de ton PC et utilise une clé USB sans fichiers importants.

## 1. Ce qu'il faut

- Un PC 64 bits avec UEFI (presque tous les PC depuis 2012). Les très vieux PC « BIOS seulement » ne sont pas pris en charge.
- Une clé USB de 1 Go ou plus. **Tout ce qu'elle contient sera effacé.**
- Les fichiers de la branche [downloads](https://github.com/zasami/Odji-os/tree/downloads) ([odji-os.7z](https://github.com/zasami/Odji-os/raw/downloads/odji-os.7z), [OdjiStick.exe](https://github.com/zasami/Odji-os/raw/downloads/OdjiStick.exe)) :
  `odji-os.7z` (l'image compressée) et, sous Windows, `OdjiStick.exe`.

## 2. Fabriquer la clé

### Sous Windows (le plus simple)

1. Télécharge `OdjiStick.exe` et `odji-os.7z` dans le même dossier.
2. Décompresse le `.7z` (clic droit › Extraire tout, ou 7-Zip) : tu obtiens `odji-os-vX.iso`.
3. Branche la clé USB, puis lance `OdjiStick.exe`. Windows peut afficher « éditeur inconnu » : le programme n'est pas
   encore signé ; clique sur « Informations complémentaires › Exécuter quand même ».
4. Le programme trouve l'image tout seul (sinon « Choisir... »). Choisis la clé, puis clique sur **Écrire**.
5. À la fin, retire la clé proprement.

Autre possibilité : **Rufus**, en mode « DD ».

### Sous Linux

```sh
7z x odji-os.7z
lsblk                              # repère la clé, par exemple /dev/sdb (PAS le disque du PC !)
sudo dd if=odji-os-vX.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

### Sous macOS

```sh
diskutil list                      # repère la clé, par exemple /dev/disk4
diskutil unmountDisk /dev/diskN
sudo dd if=odji-os-vX.iso of=/dev/rdiskN bs=4m
```

## 3. Régler le PC (une seule fois)

1. Ouvre les réglages du micrologiciel (UEFI/BIOS) au démarrage du PC. La touche dépend de la marque :

   | Marque | Réglages (setup) | Menu de démarrage |
   |---|---|---|
   | HP | F10 | F9 (ou Échap puis F9) |
   | Acer | F2 | F12 (à activer parfois dans le setup) |
   | Dell | F2 | F12 |
   | Lenovo | F1 ou F2 | F12 (ou le petit bouton Novo) |
   | ASUS | F2 ou Suppr | F8 ou Échap |
   | MSI | Suppr | F11 |

2. **Désactive Secure Boot** (Odji n'est pas encore signé). Souvent dans l'onglet « Security » ou « Boot ».
3. Laisse le mode **UEFI** (pas « Legacy » ni « CSM »).
4. Enregistre et quitte (souvent F10).

Avec BitLocker, changer ces réglages peut faire demander à Windows sa clé de récupération au prochain démarrage :
note-la avant (compte Microsoft › Appareils).

## 4. Démarrer Odji

1. Branche la clé, allume le PC et appuie sur la touche du **menu de démarrage** (tableau ci-dessus).
2. Choisis la clé USB (souvent « UEFI: nom de la clé »).
3. Le logo Odji apparaît, puis l'écran de verrouillage : appuie sur **Entrée** (pas de mot de passe au début).
4. Le bureau s'affiche. Le **terminal** s'ouvre avec **Ctrl+Alt+T**.

### Si le démarrage s'arrête

- Si l'écran de démarrage reste affiché plus de 20 secondes après « Ready », Odji écrit par-dessus ce qu'il sait :
  **prends-le en photo**, cette photo dit où le démarrage s'est arrêté.
- **Démarrage sans risque** : garde **S** (ou F8) appuyé pendant que le PC démarre. Odji démarre alors avec son journal
  affiché, sur un seul cœur, sans les pilotes les plus récents (lecteur SD Realtek, Wi-Fi Realtek, pavé tactile I2C :
  utilise une souris USB). Le démarrage suivant est normal.

## 5. Les commandes à taper

Dans le terminal (Ctrl+Alt+T) :

| Commande | Ce qu'elle montre |
|---|---|
| `diagnose` | **Le rapport complet** : toutes les commandes ci-dessous dans un seul fichier |
| `hardware` | Le processeur et chaque appareil PCI (leurs numéros) |
| `services` | Chaque pilote : lancé, en attente, arrêté, et pourquoi |
| `services log NOM` | Ce qu'un pilote a écrit (ex. `services log rtw89`, `services log xhci`) |
| `usb` | Les contrôleurs, ports et appareils USB |
| `disks` | Les disques et partitions |
| `net`, `wifi chip`, `wifi` | Le réseau, le démarrage de la puce Wi-Fi, les réseaux entendus |
| `wifi join NOM MOTDEPASSE` | Rejoindre un réseau Wi-Fi (le mot de passe n'est jamais écrit dans le journal) |
| `bluetooth` | La puce Bluetooth et les appareils entendus |
| `sound`, `beep` | Les cartes son ; un bip pour essayer le son |
| `battery`, `acpi`, `touchpad`, `touchscreen` | Portables : batterie, micrologiciel, pavé et écran tactiles |
| `gpu`, `display`, `brightness` | La carte graphique, l'écran, la luminosité |

Pour une carte graphique Intel, on peut aussi essayer `gpu engine test` puis `gpu` (ce sont des essais courts qui
reviennent tout seuls à l'image normale).

## 6. Envoyer le diagnostic

1. Dans le terminal, tape **`diagnose`** (ou demande « fais un diagnostic » à l'assistant).
   Le rapport est écrit dans `Documents/diagnostic-DATE-HEURE.txt` **et en haut de la clé USB**.
2. Éteins Odji, rebranche la clé sur un autre PC : le fichier est sur la partition **ODJIDATA** de la clé.
3. **Relis le fichier avant de le publier.** Il ne contient jamais de mot de passe ni de clé (ils sont remplacés par
   `[hidden]`), mais il contient les noms de ton matériel, les noms des réseaux Wi-Fi et des appareils Bluetooth
   entendus autour de toi. Efface ce que tu ne veux pas montrer.
4. Ouvre un [ticket « Rapport de matériel »](https://github.com/zasami/Odji-os/issues/new?template=hardware-report.md)
   et glisse le fichier `.txt` dedans (et les photos d'écran s'il y en a).

Rien n'est envoyé sur Internet par Odji lui-même : c'est toi qui choisis de publier le fichier.
