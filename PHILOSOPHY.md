# Our philosophy · Notre philosophie

Odji OS is written **from scratch in Rust, with no outside library**, so that it is fast, small and safe.
We ask the same of every application written for it.

## For developers

1. **100 % Rust.** An Odji application is a Rust program (`no_std`), built with the SDK. Rust checks memory when
   the program is compiled: no use after free, no buffer overflow, no data race in safe code. Keep `unsafe` out of
   your code; the SDK never asks you for it.
2. **No dependencies.** Only Rust's `core` and `alloc` and the SDK's `odji` crate. **No outside crate, no DLL, no
   shared library, no runtime, no framework, no interpreter**, and no code loaded or downloaded after installation.
   A package holds **one static program**. Every dependency is code nobody on your team read, size to carry, start-up
   time to wait for, and a door for the next flaw: attacks on the software supply chain come through dependencies.
   One program in one file starts at once and does exactly what it says.
3. **Secure by design.** Each application runs alone in its own memory space, with only the permissions the user
   granted in the install window. Ask for as few as possible. Never keep, show or log a password, a key or a token.
   Never send the user's data anywhere without asking. Treat everything read from a file or the network as hostile
   until checked. No software is free of bugs: these rules keep the room for them small, and the system's own checks
   hold even when an application is wrong.
4. **AI built in.** Every application declares what it can do (`functions.txt`), so the system's assistant can use
   it by name, never by pretending to click. Actions that change something always ask the user first. An application
   without its functions is not finished.
5. **Honest and calm.** Only true facts on screen: no made-up numbers, ratings or counts. What does not work yet is
   greyed "Coming soon". Light and dark, the user's language, sharp at every scale.

The Store's review checks these points: an application with an outside crate, a shared library, code loaded at run
time or a permission it does not use is refused. The SDK's `docs/philosophy.md` says the same in detail.

## Pour les développeurs (en français)

Odji OS est écrit **de zéro en Rust, sans aucune bibliothèque extérieure**, pour être rapide, léger et sûr.
Nous demandons la même chose à chaque application écrite pour lui.

1. **100 % Rust.** Une application Odji est un programme Rust (`no_std`) construit avec le kit. Rust vérifie la
   mémoire dès la compilation : pas d'accès après libération, pas de débordement, pas de course de données dans le
   code sûr. Pas d'`unsafe` dans votre code ; le kit ne vous en demande jamais.
2. **Aucune dépendance.** Seulement `core`, `alloc` et la crate `odji` du kit. **Pas de crate extérieure, pas de DLL,
   pas de bibliothèque partagée, pas de moteur ni de framework à installer**, et aucun code chargé ou téléchargé
   après l'installation. Un paquet contient **un seul programme**. Chaque dépendance, c'est du code que personne
   dans votre équipe n'a lu, du poids, du temps de démarrage et une porte pour la prochaine faille. Un seul programme
   démarre tout de suite et fait exactement ce qu'il dit.
3. **Sûre dès la conception.** Chaque application tourne seule dans sa mémoire, avec seulement les permissions que
   l'utilisateur a acceptées. Demandez-en le moins possible. Jamais de mot de passe, de clé ou de jeton gardé,
   affiché ou écrit dans un journal. Aucune donnée envoyée sans demander. Tout ce qui vient d'un fichier ou du réseau
   est vérifié avant d'être utilisé. Aucun logiciel n'est sans bug : ces règles leur laissent le moins de place
   possible, et les contrôles du système tiennent même quand une application se trompe.
4. **L'IA intégrée.** Chaque application déclare ce qu'elle sait faire (`functions.txt`) pour que l'assistant du
   système l'utilise par son nom, jamais en simulant des clics. Ce qui modifie quelque chose demande toujours
   l'accord de l'utilisateur. Une application sans ses fonctions n'est pas terminée.
5. **Honnête et calme.** Seulement des faits vrais à l'écran ; « Bientôt » pour ce qui n'existe pas encore.

Le Store refuse une application qui ne suit pas ces règles.
