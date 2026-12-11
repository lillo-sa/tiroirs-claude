🇬🇧 [English version](README.md)

# Les tiroirs : donner une mémoire à Claude quand on n'est pas codeur

> Not a coder. Honestly, I don't understand half of this stuff. 😅
> But I ask, I test, and I keep what works. Here's my method.
> Please don't ask me to explain. I wouldn't know what to say. ^^ But my AI buddies might.

## Qui je suis

Je débute depuis très peu, je n'ai aucun bagage technique et je ne sais pas coder.
Je travaille avec Claude Pro et des IA gratuites, avec lesquelles je teste mes propres prompts.
J'ai testé ce système sur Kaggle (des concours d'IA) et ça a l'air de fonctionner.
👉 https://www.kaggle.com/lillosab

## Le problème

À chaque nouvelle conversation, Claude repart presque de zéro.
Et une conversation très longue consomme plus vite ton quota.

## La solution : 3 petits fichiers texte

- **La fiche** (`CLAUDE.md`) : qui tu es et tes règles. Courte, elle est lue à chaque fois.
- **Les tiroirs** (`tiroirs/`) : un par projet, avec seulement les leçons testées. Claude n'ouvre que celui dont il a besoin.
- **Le relais** (`RELAIS.md`) : quelques lignes à la fin, « où on en est, quoi faire ensuite ». La conversation suivante reprend là.

Tu n'as pas à les écrire : le skill pose quelques questions et Claude les crée avec toi.

## Mes 3 règles

1. Rien n'est modifié sans mon accord.
2. On teste avant de dire que ça marche.
3. On complète, on n'efface pas.

## La preuve

- Testé sur mon PC : dans une conversation toute neuve, j'écris seulement « on reprend ».
  Claude retrouve le projet, la règle et la question où on s'était arrêtés, sans que je réexplique rien.
- Testé aussi en anglais, de la même façon : il a retrouvé le but, la règle et la prochaine étape.
- Test chez un vrai débutant : **en cours**. Je mettrai le résultat ici, qu'il soit bon ou mauvais.

## Essaie

Il te faut l'appli **Claude** sur ton PC, avec l'onglet **Code** (abonnement payant, Pro ou plus).

1. Télécharge ce dépôt : bouton vert **Code** → **Download ZIP**, puis dézippe-le sur ton Bureau.
2. Suis le [mode d'emploi](MODE_EMPLOI.fr.md) : 15 minutes, 3 étapes.

Pour l'utiliser dans tous tes projets : copie le dossier `.claude/skills/tiroirs` dans
`C:\Users\<ton nom>\.claude\skills\` (sur Mac : `~/.claude/skills/`).

## Le piège n°1

Ouvre toujours la conversation **dans le dossier du projet**.
Sinon Claude ne trouve ni la fiche ni le relais, et il repart de zéro. (Je me suis fait avoir deux fois.)

---

*Je ne suis ni codeur ni rien. Si ça t'aide, ou si ça casse, dis-le-moi dans l'onglet **Issues** (en français, c'est très bien).*
