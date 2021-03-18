**JS concept of Context**

Context is altijd de waarde van het trefwoord **this**. This is een verwijzing naar het object dat de momenteel uitgevoerde code 'bezit' of de functie waar deze naar wordt gekeken.

```js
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
```js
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