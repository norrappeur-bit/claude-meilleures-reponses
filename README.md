# Claude : de meilleures réponses

Des consignes prêtes à copier pour que Claude réponde plus juste, plus court et sans inventer.

*English: the instructions in [CLAUDE.en.md](CLAUDE.en.md) are ready to copy.*

## Démarrer en 2 minutes

**Dans l'application Claude**
1. Ouvre [CLAUDE.md](CLAUDE.md) et copie tout.
2. Colle le texte dans tes instructions personnelles, ou dans celles d'un projet.
3. Ouvre une nouvelle conversation.

**Dans Claude Code**
1. Copie [CLAUDE.md](CLAUDE.md) à la racine de ton projet.
2. Copie les dossiers de `skills/` dans `.claude/skills/`.

## Ce que contient le repo

| Fichier | À quoi il sert |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Les règles de base, en français |
| [CLAUDE.en.md](CLAUDE.en.md) | Les mêmes règles, en anglais |
| [skills/verifier-avant-de-repondre](skills/verifier-avant-de-repondre/SKILL.md) | Séparer ce qui est prouvé de ce qui est supposé |
| [skills/clarifier-la-demande](skills/clarifier-la-demande/SKILL.md) | Poser la bonne question, ou aucune |
| [skills/relire-et-couper](skills/relire-et-couper/SKILL.md) | Raccourcir sans perdre l'essentiel |
| [TESTS.md](TESTS.md) | Comparer les réponses avec et sans les consignes |

## Bien demander

Une bonne demande contient quatre choses :

1. **Le but** : à quoi va servir la réponse.
2. **Le contexte** : les faits, les chiffres, les fichiers.
3. **Les limites** : longueur, ton, ce qu'il faut éviter.
4. **Le résultat attendu** : un tableau, un email, une décision.

| Vague | Précis |
|---|---|
| « Améliore mon email. » | « Raccourcis cet email à 80 mots. Il s'adresse à un client en colère. But : qu'il accepte un remplacement. » |
| « Analyse mes ventes. » | « Voici mes ventes par semaine. Trouve la semaine où ça décroche et donne la cause la plus probable, avec ce qui la prouve. » |

## Limites

Ces consignes visent à réduire les erreurs, elles ne les suppriment pas. Vérifie toujours toi-même un chiffre, une loi ou une information de santé avant d'agir. Aucun gain n'est chiffré ici : fais le test avec [TESTS.md](TESTS.md) sur tes propres demandes.

## Contribuer

Ouvre une issue avec ta demande, la réponse obtenue et la réponse attendue. Retire d'abord toute donnée privée.

Projet indépendant, non affilié à Anthropic. Licence MIT.
