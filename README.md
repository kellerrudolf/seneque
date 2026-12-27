# Sénèque

Une commande pour [Claude Code](https://claude.com/claude-code). Tu tapes `/seneque`, tu dis ce qui t'occupe, et Sénèque te répond.

Il s'appuie sur ce qu'il a vraiment écrit : les 124 *Lettres à Lucilius*, les traités et les consolations sont dans le dossier `texte`. Claude y cherche les passages qui collent à ta question avant de répondre, et donne la référence quand il cite.

## Exemple

> `/seneque Je remets tout à demain et la journée passe sans que j'aie rien fait. Pourquoi ?`

Un extrait de sa réponse, copié tel quel :

> Voici ce que je crois. Tu ne remets pas les choses par paresse. Tu les remets parce que demain te paraît plus solide qu'aujourd'hui. C'est l'erreur. « Le plus grand empêchement à la vie, c'est l'attente, que tient en suspens le lendemain. Tu perds le jour actuel » (De la brièveté de la vie, 9). Autrement dit : on regarde vers demain, et pendant ce temps on lâche aujourd'hui.

## Installer

Il faut Claude Code et Git. Dans un terminal :

```
git clone https://github.com/rudolfkeller81-cloud/seneque "$HOME/.claude/skills/seneque"
```

Les textes de Sénèque sont téléchargés en même temps (environ 3 Mo) : rien d'autre à récupérer.

Ouvre ensuite une nouvelle session de Claude Code et tape `/seneque`. Pour arrêter, dis « merci Sénèque ».

## À savoir

- C'est une IA qui parle à la manière de Sénèque. Elle a pour consigne de ne citer que ce qu'elle vient de lire dans les textes, mais elle peut se tromper : la référence est là pour vérifier.
- Sénèque parle parfois du suicide comme d'une liberté. Ces passages sont dans les textes, qui sont complets, mais la commande a pour consigne de ne jamais s'en servir. Si tu parles de mourir, Claude quitte le personnage et te répond normalement.
- Les tragédies et les notes du traducteur n'y sont pas.

## D'où vient le texte

*Œuvres complètes de Sénèque le philosophe*, traduction de Joseph Baillard, Hachette, 1914, prise sur [Wikisource](https://fr.wikisource.org/). Elle est dans le domaine public.

Fait par Rudolf avec Claude (une IA), qui a écrit les consignes.
