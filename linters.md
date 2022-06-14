# Linters

Linters helpen je om je code foutloos en consistent te schrijven. Het kan ervoor zorgen dat je niet lang naar een fout aan het zoeken bent, en het is handig als je met meerdere mensen aan een project werkt. De linter die ik heb gebruikt is ESLint. Ik heb dit gedownload via de commandline met:
```
npm install eslint
```

Bij het gebruiken van ESLint heb je een .eslintrc.js bestand nodig. Dit gebruik je om je linter te configureren naar hoe jij dat wilt. De code die ik heb toegevoegd hieraan is:
```
    "env": {
        "browser": true,
        "es2021": true
    },
    "parserOptions": {
        "ecmaVersion": "latest",
        "sourceType": "module"
    },
    "rules": {
        "semi": ["error", "always"],
        "quotes": ["error", "double"]
    }
```

# Formatter
Als formatter gebruik ik prettier. Dit heb ik gedownload als extention in VSC. Om deze te gebruiken doe ik CMD + Shift + P. En dan kan je je formatter gebruiken.

Bronnen:
- ESlint: https://eslint.org/
- Prettier: Gedownload vanuit VSC zelf



