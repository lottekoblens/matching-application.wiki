# Front-end

## Content
[Progressive Enhancement](https://github.com/lottekoblens/matching-application/wiki/Front-end-Week-1:-Progressive-Enhancement-Findings)

## Front-end Week 1: Progressive Enhancement Findings

**Progressive Enhancement** is als het ware een bepaalde ontwerpfilosofie, deze filosofie is de basislijn van de essentiële inhoud en biedt functionaliteit aan zoveel mogelijk gebruikers. De best mogelijke ervaring is dan alleen bruikbaar voor de gebruikers van de meest moderne browsers die dus in staat zijn om alle vereiste code uit te kunnen voeren. Iedereen heeft dus toegang tot de basisinhoud en functionaliteiten van een website. Hierbij maakt het niet uit via welke browser dit gebeurt of hoe goed de internetverbinding is. Wanneer iemand dus gebruik maakt van een moderne, geavanceerde browser dan wordt er een betere versie van de pagina getoond.

**Kernprincipes van Progressive enhancement:**
- De basisinhoud van een webpagina moet toegankelijk zijn voor alle webbrowsers 
- De basis functionaliteiten van een webpagina moeten ook toegankelijk zijn voor alle webbrowsers 
- Alle inhoud zit in ‘dunne’, semantische opmaak 
- Verbeterde lay-out wordt geleverd door CSS dat extern is gekoppeld 
- Verbeterde enhancement wordt geleverd door extern gekoppelde JavaScript
 - Er wordt rekening gehouden met de voorkeuren van de webbrowser van de eindgebruiker

Progressive enhancement wordt op de volgende manier toegepast in de praktijk: voor een website wordt eerst alleen een basiservaring ontwikkelt die toegankelijk is voor alle browser. Hierbij wordt alleen gebruik gemaakt van HTML en CSS en niet van JavaScript. Wanneer de browser ‘modern’ is dan pas wordt de JavaScript ingeladen.

Tevens verbeter je door Progressive enhancement ook de SEO. Je zorgt met PE er namelijk voor dat de basisinhoud ook altijd toegankelijk is voor de spiders van de zoekmachines. Je voorkomt dat er dynamische content wordt getoond die de spider kan hinderen bij het crawlen van de inhoud van de webpagina.

**Bronnen:**
- MDN Web Docs. (2020, 15 september). Progressive Enhancement - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. Geraadpleegd op 9 februari 2021, van https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement
- Veroude, S. (2015, 18 mei). Ontwikkelen met progressive enhancement · Fronteers. Geraadpleegd op 9 februari 2021, van https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement
- freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 9 februari 2021, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
- Wikipedia contributors. (2021, 8 februari). Progressive enhancement. Geraadpleegd op 9 februari 2021, van https://en.wikipedia.org/wiki/Progressive_enhancement#:%7E:text=Progressive%20enhancement%20is%20a%20strategy,Internet%20connection%20of%20the%20user.

## Front-end: Codeplan

![Codeplan](https://i.imgur.com/PkOJGjc.png)

## Front-end: First progress session

Als feedback heb ik gehad dat ik ervoor kan zorgen dat de images zonder css ook op het juiste formaat weergegeven kunnen worden door ze in Photoshop het juiste formaat te geven. En als je een image in de database wil zetten, dan zet je als het ware het path van de image in de database en niet de image zelf, dus daar kan ik dan ook rekening mee gaan houden.

## Front-end: Scope
JS concept of Scope

Een **global** variabele is gedeclareerd buiten een functie. Deze variabele is te gebruiken door alle functies en scripts. 
Een **local** variabele is gedeclareerd binnen een functie, dus de variabele is lokaal voor de functie en zijn dus alleen toegankelijk vanuit de functie.

**Hoisting**

Maakt niet uit dat je variabele pas onderaan definieert, javascript verplaatst het als het ware naar de top en kan het dan gewoon gebruiken. Je moet dan wel de variabele bijvoorbeeld aanroepen aan de top.

Een codeblok in JavaScript definieert een scope voor variabelen die worden gedeclareerd met **let** en **const**:
```
if (true) {
  // "if" block scope
  const message = 'Hello';
  console.log(message); // 'Hello'
}
console.log(message); // throws ReferenceError
```
De eerste console.log zal werken, want message is gedefinieerd in de if, dus in de block scope. De tweede console.log zal niet werken aangezien deze buiten de if-statement staat. Het codeblok van if, for, while-instructies creëert ook een scope.

**Var** is dan weer niet block scoped, dus wanneer de volgende code wordt gerund, zal het wel werken:
```
if (true) {
  // "if" block scope
  var count = 0;
  console.log(count); // 0
}
console.log(count); // 0
```
Bij beide console.log komt er dus 0. Een codeblok creëert geen bereik voor var-variabelen, maar een functie-body wel. 

Function scope: een functie in JavaScript definieert een scope voor variabelen die zijn gedeclareerd met var, let en const.
```
function run() {
  // "run" function scope
  var message = 'Run, Forrest, Run!';
  console.log(message); // 'Run, Forrest, Run!'
}
run();
console.log(message); // throws ReferenceError
```
**Nested scopes**
Scopes kunnen genest worden. 
```
function run() {
  // "run" function scope
  const message = 'Run, Forrest, Run!';
  if (true) {
    // "if" code block scope
    const friend = 'Bubba';
    console.log(message); // 'Run, Forrest, Run!'
  }
  console.log(friend); // throws ReferenceError
}
run();
```
Het if code block is genest in de functie scope. Een cope in een andere scope wordt ook wel een **inner scope** genoemd. En de functie scope wordt hier dan de **outer scope** genoemd.

**Bronnen:**
- Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Geraadpleegd op 22 februari 2021, van https://dmitripavlutin.com/javascript-scope/ 
- Kondov, A. (2017, 18 mei). Understanding JavaScript: Scope | Hacker Noon. Geraadpleegd op 22 februari 2021, van https://hackernoon.com/understanding-javascript-scope-1d4a74adcdf5

## Front-end: Context
JS concept of Context

Context is altijd de waarde van het trefwoord **this**. This is een verwijzing naar het object dat de momenteel uitgevoerde code 'bezit' of de functie waar deze naar wordt gekeken.

```
var a = 20;
function gx () {
    return this;
}
function fx () {
    return this.a;
}
function fy () {
    return window.a;
}
console.log(gx() === window);
// => True
console.log(fx());
// => 20
console.log(fy());
// => 20
```
This wordt dus bepaald door hoe een functie wordt aangeroepen. 
```
var o = {
  prop: 37,
  f: function() {
    return this.prop;
  }
};

console.log(o.f());
// => 37
```
Wanneer een functie wordt aangeroepen als een methode van een object, wordt dit gezet op het object waarop de methode wordt aangeroepen.

Als je bijvoorbeeld binnen een functie zegt: "this.accoutNumber", verwijst u naar de eigenschap "accoutNumber", die hoort bij het object waartoe die functie behoort. Als het object "foo" een methode heeft die "bar" wordt genoemd, verwijst het JavaScript-trefwoord "this" in "bar" naar "foo". Als de functie "bar" werd uitgevoerd in de globale scope, dan verwijst “this” naar het vensterobject. Het is belangrijk om in gedachten te houden dat u de context waarin een functie wordt uitgevoerd, kunt wijzigen door de JavaScript-methode call () of apply () te gebruiken. Dit verandert op zijn beurt de betekenis van “this” binnen die functie wanneer deze wordt uitgevoerd.

**Bronnen:**
- Chisholm, K. (2021, 10 februari). What is the difference between scope and context in JavaScript. Geraadpleegd op 22 februari 2021, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/
- Witkowski, M. (2020, 16 januari). The many faces of `this` in javascript - Pragmatists. Geraadpleegd op 22 februari 2021, van https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e#:%7E:text=Context%20in%20JavaScript%20is%20related,how%20a%20function%20is%20invoked.
- Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Geraadpleegd op 22 februari 2021, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

