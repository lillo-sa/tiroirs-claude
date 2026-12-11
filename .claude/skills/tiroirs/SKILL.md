---
name: tiroirs
description: Donne une mémoire à un projet avec une fiche, des tiroirs et un relais. Gives a project a memory with a sheet, drawers and a relay. À utiliser quand la personne dit « range-moi ça », « retiens ça », « passe le relais », « on reprend », or says "save this", "remember this", "pass the relay", "pick up where we left off".
---

# Les tiroirs : une mémoire simple

La personne n'est peut-être pas codeuse. Parle simplement, sans jargon.
Réponds toujours dans la langue de la personne (français, anglais…), et écris les fichiers dans cette langue.

## Règles
1. Montre ce que tu vas écrire et attends son « oui » avant de modifier un fichier.
2. Ne dis pas qu'une chose marche si elle n'a pas été testée.
3. Complète les fichiers sans effacer. Avant de réécrire, garde une copie dans `archives/`.
4. N'écris jamais de mot de passe, de clé ni d'information privée.

## Les 3 fichiers
- `CLAUDE.md` (la fiche) : qui est la personne, son but, ses règles. 30 lignes au plus.
- `tiroirs/<projet>.md` (un tiroir par projet) : seulement les leçons testées, une par ligne, avec la date.
- `RELAIS.md` : où on en est, la prochaine étape, les pièges. 15 lignes au plus.

## Première fois
Pose ces questions une par une : Comment t'appeler ? Quel est ton projet ? Quelle règle ne dois-je jamais oublier ?
Puis crée les 3 fichiers. Dans la fiche, écris : « Au début d'une conversation, lis RELAIS.md. Avant de travailler sur un projet, lis son tiroir. »

## « Retiens ça »
Demande : « Est-ce que c'est testé ? » Si oui, une ligne dans le tiroir. Sinon, dans le relais, marquée « à tester ».

## « Passe le relais »
Mets à jour `RELAIS.md`, puis donne la phrase à coller dans la prochaine conversation.
