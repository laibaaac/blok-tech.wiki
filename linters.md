# Linters
## Wat zijn linters?
"Linter is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs" (Wikipedia, 2022)
Linters is een tool die checkt voor errors, spelling, komma's. Zo weet je dat je altijd een schone code gebruikt.

## Eslint
Ik heb in mijn text editor gekeken naar verschillende linters extensions, De 2 meest populaire waren Sasslint en ESlint. 
Ik ging beide onderzoeken en ik zag dat ik niet veel over Sasslint kon vinden, hoe het precies werkt en als het beginners friendly is. 
Ik heb uiteindelijk gekozen voor ESlint, je kan veel over ESlint vinden. Ze hebben ook een officiële site, waar ze alles uitleggen. Via de getting started guide op de website heb ik mijn ESlint in mijn text editor toegepast. 


## Hoe werkt het?

Eslinter eerst installeren
`npm install eslinter`

een eslintrc.json file maken 

`In de file moet de volgende code komen`
`{`
    `"env": {`
        `"browser": true,`
        `"es2021": true`
    `},`
    `"extends": "eslint:recommended",`
    `"parserOptions": {`
        `"ecmaVersion": "latest"`
    `},`
    `"rules": {`
        `"semi": ["error", "always"],`
        `"quotes": ["error", "double"]`
    `}`
    
`}`


## Gebruik
Na het installeren kwam het automatisch in mijn files. Wanneer eslinter een error ontdekt, zet het een rode streepje onder de code die error heeft. Soms wanneer je erover hovert met je muis, krijg je een suggestie hoe je het kan oplossen. 
Wel handig, maar soms kan het irritant zijn, je krijgt te maken met errors die geen errors zijn, dan kan je op de optie disable eslinter on this line, dan zie je de rode error niet meer.




Bron: https://en.wikipedia.org/wiki/Lint_%28software%29

https://eslint.org/docs/user-guide/getting-started