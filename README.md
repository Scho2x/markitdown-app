# Convertisseur Markdown

Petite app Mac pour convertir des documents en Markdown avec [MarkItDown](https://github.com/microsoft/markitdown), sans passer par le Terminal.

Tu glisses tes fichiers à gauche, le Markdown sort à droite.

**Essayer en ligne :** https://scho2x.github.io/markitdown-app/ (version navigateur, conversion simplifiée)

## Ce que ça fait

- Convertit PDF, Word (.docx), Excel (.xlsx, .xls), PowerPoint (.pptx), CSV, HTML, JSON, TXT…
- Plusieurs fichiers à la fois
- Bouton **Copier** pour coller le résultat ailleurs (Claude, mail, Notion…)
- Enregistre chaque `.md` dans **Bureau › Markdown** (option désactivable)
- Prévient quand un PDF est un scan (sans texte exploitable)

## Deux modes

| Où la page est ouverte | Moteur utilisé |
|---|---|
| App Mac installée depuis Claude, avec l'accès autorisé | **Le vrai MarkItDown**, identique au Terminal |
| Navigateur, iPhone, aperçu | Conversion simplifiée en JavaScript, dans le navigateur |

Dans les deux cas, les fichiers restent sur l'ordinateur : rien n'est envoyé sur Internet.

## Prérequis pour le vrai MarkItDown

MarkItDown doit être installé sur le Mac. Dans le Terminal :

```bash
brew install python@3.13 pipx
pipx ensurepath
# fermer et rouvrir le Terminal
pipx install --python /opt/homebrew/bin/python3.13 'markitdown[all]'
```

MarkItDown fonctionne avec Python 3.10 à 3.14.

L'app cherche `markitdown` dans `~/.local/bin`, `/opt/homebrew/bin` et `/usr/local/bin`.

## Fichiers

- `index.html` : toute l'app (HTML, CSS et JavaScript dans un seul fichier)

## Limites

- Un PDF scanné (une image) ne donne presque rien : il faudrait un OCR.
- En mode navigateur, les tableaux des PDF sortent en lignes de texte, pas en tableaux Markdown.
- Les anciens formats `.doc` et `.ppt` ne sont pas pris en charge en mode navigateur.

## Licence

MIT
