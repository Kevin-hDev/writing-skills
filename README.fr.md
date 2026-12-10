# Skills d'écriture pour Claude

[English version](README.md)

Deux skills qui changent la façon dont Claude écrit pour toi.

| Skill | Ce qu'elle fait | Langue |
|---|---|---|
| [`style-workshop`](style-workshop/) | Un atelier guidé qui apprend comment *tu* écris, puis installe ton style : Claude écrit avec tes mots et te parle comme tu le veux. | Toutes les langues (la skill est écrite en anglais) |
| [`anti-slop`](anti-slop/) | Des règles et un petit détecteur qui retirent des textes en français les tics d'écriture des IA : importance gonflée, listes de trois, contrastes vides, conclusions toutes faites. | Français |

## style-workshop

Pas besoin d'avoir des textes à toi pour commencer : de courts exercices les remplacent. Un premier style prend quinze à vingt minutes.

1. **Le cadre.** Tu choisis ce que tu construis : un style d'écriture global, un style par usage (mails, publications, site, histoires, CV…), et la façon dont Claude te parle en conversation. Tu dis aussi ce que Claude ne doit jamais mentionner pour toi.
2. **Le recueil.** Tu choisis comment tu donnes de la matière : des textes que tu as déjà écrits, des duels rapides entre deux tournures, des paragraphes exagérés que tu réécris avec tes mots, ou de l'écriture libre.
3. **L'analyse.** Claude tire de tes réponses des constats, chacun appuyé sur ce que tu as vraiment écrit. Une seule réponse ne devient jamais une habitude.
4. **Le récap et le test.** Tu corriges ce que Claude a mal compris, puis tu compares des textes écrits avec et sans ton style.
5. **La création et l'installation.** Ton style devient une skill nommée `my-style`, avec deux fichiers de règles : ce que Claude ne dit jamais pour toi, et comment il te répond en conversation. Tu l'installes pour tous tes projets ou pour un seul.

Tu peux faire une pause à chaque étape et reprendre plus tard, même dans une nouvelle session ouverte dans un autre dossier. L'atelier garde un brouillon là où il a commencé, et un fichier de suivi, `~/.claude/my-style-index.md`, qui renvoie vers tes styles et tes ateliers en cours. Relance-le plus tard pour ajouter un usage, ou pour corriger ton style à partir d'un texte que Claude a raté.

Pour commencer, dis à Claude par exemple « écris comme moi », « on va revoir ta façon d'écrire et de me parler », ou appelle la skill par son nom.

## anti-slop

Une IA écrit en revenant à la moyenne : elle remplace le fait précis, rare, par une formule générique et flatteuse qui irait à n'importe quel sujet. La skill demande un fait par phrase, donne une liste de référence des tics avec des exemples réécrits, et fournit un détecteur :

```bash
python -I scripts/detecter_tics.py <fichier>
```

Tu le lances depuis le dossier de la skill. Il demande Python 3.11 ou plus récent, rien d'autre. Code de sortie 0 : aucune alerte ; 1 : des alertes ; 2 : une erreur. Ajoute `--voix-off` pour un texte de voix off. Tests : `python -I -m unittest discover -s scripts/tests -t scripts`.

## Installation

Copie le dossier d'une skill à l'un de ces endroits :

- `~/.claude/skills/` pour t'en servir dans tous tes projets ;
- `.claude/skills/` à la racine d'un projet pour ne t'en servir que là.

Une nouvelle session de Claude Code la trouve. Sur claude.ai, où Claude ne peut pas écrire de fichiers, `style-workshop` marche quand même : il te remet les fichiers produits avec la marche à suivre pour les installer.

## Licence

- `style-workshop` et les fichiers à la racine de ce dépôt : [MIT](LICENSE).
- `anti-slop` : [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr), parce que sa liste de tics est adaptée de la page « Signs of AI writing » de Wikipédia, publiée sous cette licence. La source et ce qui a été changé sont dans [anti-slop/LICENCE.md](anti-slop/LICENCE.md).

L'historique des versions est dans le [CHANGELOG](CHANGELOG.md).
