# Ansvarstagande
Oavsett vilken funktion DU väljer att använda så tar DU ansvaret.

**Byt ut texten för alla paragrafer**
```javascript
const paragraphs = document.getElementsByTagName("p");
for (let p of paragraphs) {
  p.innerText = "Något gick fel, ring Loopia eller Manpower.";
}
```

**Inaktivera mus-högerklick**
```javascript
document.addEventListener("contextmenu", function (e) {
  e.preventDefault();
});
```

**Byt ut ALLA bilder på hela webbplatsen**
```javascript
const images = document.getElementsByTagName("img");
for (let img of images) {
  img.src = "https://via.placeholder.com/150";
}
```

**Ta bort ALLA bilder från webbplatsen**
```javascript
const images = document.querySelectorAll("img");
images.forEach(img => {
img.remove();
});
```

**Generera 500 000 K och placera dom i en paragraf och lägg den på sidan**
```javascript
let newPara = document.createElement("p");
newPara.innerText = "K".repeat(500000); 
document.body.appendChild(newPara);
```

**Generera 500 000 olika tecken, placera dom i en paragraf och lägg den på sidan**
```javascript
let newPara = document.createElement("p");
const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
let result = "";
for (let i = 0; i < 500000; i++) {
  result += chars.charAt(Math.floor(Math.random() * chars.length));
}
newPara.innerText = result;
document.body.appendChild(newPara);
```

**Förhindra submit av formulär**
```javascript
document.querySelector("form").addEventListener("submit", function(e) {
  e.preventDefault();
});
```

**Skicka alla besökare, efter 5 sekunder, till vardå??**
```javascript
setTimeout(function() {
  window.location.href = "https://pornhub.com";
}, 5000);
```

---

## Riktigt Roliga

1. Detta är ett av de mest effektiva sätten att få en webbläsare att krascha genom att äta upp allt RAM-minne. Hur då? Genom att skapa oändligt många element i en loop fylls minnet snabbt.

```javascript
while (true) {
  let div = document.createElement("div");
  div.innerText = "Skriv vad du vill här...";
  document.body.appendChild(div);
}
```

2. Denna funktion skapar en händelselyssnare som i sin tur skapar två nya händelselyssnare varje gång man rör musen. Det skapar en exponentiell tillväxt av processer som sänker CPUn på några sekunder.

```javascript
function funnyChaos() {
  window.addEventListener("mousemove", () => {
    funnyChaos();
    funnyChaos();
  });
}
funnyChaos();
```

3. Genom att använda en while-loop med ett tidsobjekt tvingar man CPU:n att jobba på 100% utan att någonsin pausa för att rendera grafiken. Detta kallas för en "Busy Wait".

```javascript
function frysskiten(ms) {
  const start = Date.now();
  // körs konstant och blockerar allt annat tills tiden gått ut
  while (Date.now() - start < ms) {
    // CPU:n går på högvarv, men det händer inte ett skit på skärmen
  }
}
frysskiten(6000000000);
```

4. En funktion som anropar sig själv två gånger utan ett basfall. Detta fyller "Call Stack" (anropsstacken) extremt snabbt och leder till ett `RangeError: Maximum call stack size exceeded`, men inte förrän den har laggat ner systemet rejält.

```javascript
function bomb() {
  bomb();
  bomb();
}
bomb();
```

5. Vissa reguljära uttryck lider av "Catastrophic Backtracking". Om man kör ett sådant uttryck mot en lång sträng kommer sökningen att ta miljarder år att slutföra, vilket låser hela processen.

```javascript
const scaryRegex = /([a-zA-Z]+)*$/; 
const longString = "En mycket lång sträng med många tecken som inte matchar!".repeat(100000);
scaryRegex.test(longString);
```

**Ha så roligt!**
