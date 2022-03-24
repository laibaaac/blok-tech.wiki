# Templating

## Wat is een template engine?
"Met een Template engine kunt u statische template bestanden gebruiken in uw toepassing. Tijdens runtime vervangt de template engine variabelen in een template bestand door werkelijke waarden en transformeert het template in een HTML-bestand dat naar de client wordt verzonden. Deze aanpak maakt het gemakkelijker om een ​​HTML-pagina te ontwerpen" (~ Express.js)
Dus een template engine maakt je HTML een statische bestand. 
Ik heb hieronder onderzocht waarom ik uiteindelijk voor EJS als template engine heb gekozen.

## Waarom EJS 
Ik ging op zoek naar template engines, die beginners friendly zijn. Ik kreeg 2 keuzes, EJS of Handlebars. 
Uiteindelijk heb ik EJS gekozen. EJS is makkelijk om te downloaden, EJS maakt gebruik van HTML 5 en om dynamische data te linken moet je alleen <% %> gebruiken in je HTML. 

## Installatie
EJS was makkelijk te downloaden, ik voerde de volgende stappen uit:
* EJS pakket installeren = npm install ejs

Na het installeren kwam EJS in mijn server te staan

`{`
  `"name": "blok-tech-",`
  `"version": "1.0.0",`
  `"description": "like feature",`
  `"main": "helloworld.js",`
  `"scripts": {`
    `"start": "nodemon server.js",`
    `"test": "echo \"Error: no test specified\" && exit 1"`
  `},`
  `"repository": {`
    `"type": "git",`
    `"url": "git+https://github.com/laibaaac/blok-tech.git"`
  `},`
  `"author": "laiba choudhry",`
  `"license": "MIT",`
  `"bugs": {`
    `"url": "https://github.com/laibaaac/blok-tech/issues"`
  `},`
  `"homepage": "https://github.com/laibaaac/blok-tech#readme",`
  `"dependencies": {`
    `"ejs": "^3.1.6",`
    `"express": "^4.17.3",`
    `"gulp": "^4.0.2",`
    `"gulp-concat": "^2.6.1",`
    `"haversine": "^1.1.1",`
    `"mongodb": "^4.4.1"`
  `},`
  `"devDependencies": {`
    `"eslint": "^8.11.0",`
    `"nodemon": "^2.0.15"`
  `}`
`}`

`## HTML`
`In de HTML komt EJS uiteindelijk zo te staan:`
`<% if (user) { %>`
  `<h2><%= user.name %></h2>`
`<% } %>`




Bron: https://expressjs.com/en/guide/using-template-engines.html#:~:text=A%20template%20engine%20enables%20you,to%20design%20an%20HTML%20page.

https://www.npmjs.com/package/ejs