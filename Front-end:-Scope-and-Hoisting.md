## Scope/Hoisting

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

**Function scope:** een functie in JavaScript definieert een scope voor variabelen die zijn gedeclareerd met var, let en const.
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