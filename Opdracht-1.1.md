## 1 Progressive Enhancements Onderzoeken

Voor opdracht 1.1 moesten we een een groep van 6 personen de volgende features onderzoeken:
 
1. Afbeeldingen uitzetten
2. Custom fonts uitzetten
3. Kleuren uitzetten & kleurenblindheid instellen
4. Muis/Trackpad werkt niet
5. Breedband internet uitzetten
6. JavaScript (volledig)
7. Cookies niet accepteren
8. LocalStorage doet het niet

Van deze 8 features moest ieder 2 features onderzoeken. Ik heb gekozen voor de volgende twee:

1. JavaScript (volledig)
2. LocalStorage doet het niet

De uitwerking van de onderzoeken zijn hieronder te lezen.

### JavaScript

<details>
 <summary>Onderzoek: JavaScript uitschakelen</summary>

## Inhoudsopgave

* [Chrome](#Chrome)
  * [Stappen](#Stappen)
* [Firefox](#Firefox)
  * [Stappen](#Stappen)
* [Safari](#Safari)
  * [Stappen](#Stappen)
* [Andere mogelijkheden voor uitschakelen van JavaScript](#Andere-mogelijkheden-voor-uitschakelen-van-JavaScript)
  * [Chrome](#Chrome)
  * [Chrome en Firefox](#Chrome-en-Firefox)
* [Hoe te controleren of JavaScript is ingeschakeld](#Hoe-te-controleren-of-JavaScript-is-ingeschakeld)
* [Bronnen](#Bronnen)

## Chrome

### Stappen

Om JavaScript in Chrome uit te zetten moet je de volgende stappen doorlopen. Als je het weet is het erg simpel.

**Stap 1**

Ga naar het menu rechtsboven door op het icoontje met de drie stippen onder elkaar te klikken.

![menu icon](https://user-images.githubusercontent.com/23479038/76997969-92d7b180-6954-11ea-8504-c42eef9f6b8e.png "Chrome Stap 1 - menu icon")

**Stap 2**

Kies `Settings`.

![Chrome Stap 2](https://user-images.githubusercontent.com/23479038/76997958-8e12fd80-6954-11ea-9744-4772dcd44ccd.png "Chrome Stap 2")

**Stap 3**

Ga onder het kopje `Privacy and security` naar `Site settings`.

![Chrome Stap 3](https://user-images.githubusercontent.com/23479038/76998052-b26eda00-6954-11ea-81a9-dd895c57bffe.png "Chrome Stap 3")

**Stap 4**

Ga naar `JavaScript`.

![Chrome Stap 4](https://user-images.githubusercontent.com/23479038/76998066-b8fd5180-6954-11ea-9c35-490686b718e3.png "Chrome Stap 4")

**Stap 5**

Zet de switch bij `Allowed (recommended)` uit.

![Chrome Stap 5](https://user-images.githubusercontent.com/23479038/76998088-c4e91380-6954-11ea-83fa-b710b2097821.png "Chrome Stap 5")


## Firefox

### Stappen

Voor Firefox is het iets ingewikkelder om JavaScript uit te zetten, aangezien je dit niet gewoon in de instellingen kan doen. Hiervoor moet je naar een verborgen config pagina.

**Stap 1**

Ga via de navigatiebalk van Firefox naar `about:config`

**Stap 2**

Aanvaard het risico door op de knop te drukken.

![Firefox Stap 2](https://user-images.githubusercontent.com/23479038/76998226-ff52b080-6954-11ea-9a41-55294a8e2ae4.png "Firefox Stap 2")

**Stap 3**

Type `javascript` in de zoekbalk.

![Firefox Stap 3](https://user-images.githubusercontent.com/23479038/76998234-01b50a80-6955-11ea-8a69-117d430a2631.png "Firefox Stap 3")

**Stap 4**

Dubbelklik op `javascript:enabled` om hem uit te zetten. Als dit goed gaat komt er `false` te staan in plaats van `true`.

![Firefox Stap 4](https://user-images.githubusercontent.com/23479038/76998239-04176480-6955-11ea-9025-2ec5f6cc1cc6.png "Firefox Stap 4")

## Safari

### Stappen

Bij Safari is JavaScript uitzetten het makkelijkst om te doen. Dit aangezien je alleen naar de instellingen hoeft te gaan en dat een vinkje bij security uit hoeft te zetten.

**Stap 1**

Ga naar `Safari > Preferences`.

![Safari Stap 1](https://user-images.githubusercontent.com/23479038/76998308-2b6e3180-6955-11ea-9146-08a76bb2789e.png "Safari Stap 1")

**Stap 2**

Ga naar de tab `Security`.

![Safari Stap 2](https://user-images.githubusercontent.com/23479038/76998320-2e692200-6955-11ea-94fc-51e56d91e3fd.png "Safari Stap 2")

**Stap 3**

Zet het vinkje bij `Web content: Enable JavaScript` uit.

![Safari Stap 3](https://user-images.githubusercontent.com/23479038/76998326-2f01b880-6955-11ea-9e86-5389a681d035.png "Safari Stap 3")

## Andere mogelijkheden voor uitschakelen van JavaScript

### Chrome

Bij Chrome kan je in DevTools ook JavaScript uitzetten om te testen wat er met een website gebeurt als JavaScript uitstaat. [Hier](https://developers.google.com/web/tools/chrome-devtools/javascript/disable) kan je lezen hoe dat moet.

### Chrome en Firefox

Ook kan je een plug-in downloaden voor Chrome en Firefox waarmee je JavaScript (en andere instellingen) in en uit kan schakelen. Deze plug-in heet [Web Developer](https://chrispederick.com/work/web-developer/ "Web Developer Plugin").

## Hoe te controleren of JavaScript is ingeschakeld

Het is lastig om server-side al te controleren of JavaScript is ingeschakeld of niet. Maar om ervoor te zorgen dat je website ook goed draait wanneer er JavaScript is uitgeschakeld, kan je het HTML-element [<noscript>](https://www.w3.org/TR/html52/semantics-scripting.html#the-noscript-element "Uitleg <noscript>") gebruiken. Wanneer JavaScript is ingeschakeld zullen de children van het element niet zichtbaar zijn, maar wanneer JavaScript is uitgeschakeld zijn ze dat wel.

Alhoewel het af te raden is, kan je dit ook bereiken door inline styles te gebruiken. Zoals in dit voorbeeld van Stack Overflow te zien is:

![Voorbeeld Stack Overflow](https://user-images.githubusercontent.com/23479038/76998395-50fb3b00-6955-11ea-8511-6afd2709cbbf.png "Voorbeeld Stack Overflow")

## Bronnen

- [Chrome JavaScript uitschakelen](https://nl.ccm.net/faq/2001-javascript-uitschakelen-in-google-chrome)
- [Firefox JavaScript uitschakelen](https://www.technipages.com/firefox-enable-disable-javascript)
- [Safari JavaScript uitschakelen](https://appsliced.co/ask/how-do-i-disable-javascript-in-safari)
- [Chrome DevTools JavaScript uitschakelen](https://developers.google.com/web/tools/chrome-devtools/javascript/disable)
- [Web Developer Plug-in](https://chrispederick.com/work/web-developer/)
- [Stack Overflow voorbeeld controleren JavaScript inline styles](https://stackoverflow.com/questions/121203/how-to-detect-if-javascript-is-disabled)
- [HTML noscript element voor controleren JavaScript](https://www.w3.org/TR/html52/semantics-scripting.html#the-noscript-element)
</details>

### LocalStorage doet het niet

<details>
 <summary>Onderzoek: LocalStorage</summary>

## Inhoudsopgave

* [Cookies vs LocalStorage](#Cookies-vs-LocalStorage)
* [LocalStorage verwijderen](#LocalStorage-verwijderen)
  * [Developer Tools](#Developer-Tools) 
  * [Browser](#Browser)
* [Bronnen](#Bronnen)

## Cookies vs LocalStorage

- Cookies zijn server-side en LocalStorage is client-side.

- Cookies hebben een maximale grootte van 4KB (4095 bytes) in tegenstelling van LocalStorage die een maximale grootte 
heeft van 5MB.

- LocalStorage gedraagt zich meer als permanente cookies in termen van vervaldatum. Gegevens worden niet 
automatisch vernietigd, tenzij deze worden gewist via JavaScript-code. Dit kan goed zijn voor grotere 
hoeveelheden gegevens die voor langere tijd moeten worden opgeslagen. Met LocalStorage kun je niet alleen 
`strings` opslaan, maar ook Javascript-primitieven en objecten.

- Cookies kunnen verlopen, terwijl LocalStorage met de hand verwijderd moet worden. Dit maakt LocalStorage 
meer permanent.

- Cookie zijn makkelijker voor gebruikers om uit te schakelen dan LocalStorage.

- Cookies zijn kleiner en sturen serverinformatie terug bij elk HTTP-verzoek, terwijl LocalStorage groter is en 
informatie aan de client-side kan bevatten.

- Een van de belangrijkste verschillen is dat, in tegenstelling tot cookies, gegevens niet bij elk HTTP-verzoek 
heen en weer hoeven te worden gestuurd. Dit vermindert het totale verkeer tussen de client en de server en de 
hoeveelheid verspilde bandbreedte. Dit komt omdat gegevens worden opgeslagen op de lokale schijf van de gebruiker 
en niet worden vernietigd of gewist door het verlies van een internetverbinding.

## LocalStorage verwijderen

### Developer Tools

**Chrome**

In dit [artikel](https://developers.google.com/web/tools/chrome-devtools/storage/localstorage?utm_source=devtools) 
kan je lezen hoe je via Dev Tools (`inspector`) de LocalStorage van websites van verwijderen.

**Firefox**

Om de LocalStorage ver websites te verwijderen via Firefox moet je de volgende stappen doorlopen.

1. Ga naar de website waarvan je de LocalStorage wilt verwijderen.

2. Op de `inspector`.

  - Rechtermuisklik in browser.
  - Kies `Inspect Element`.

3. Ga naar de tab `Storage`.

![Firefox Stap 3](https://user-images.githubusercontent.com/23479038/76998453-6b351900-6955-11ea-824c-03644d5eb1e6.png "Firefox Stap 3")

4. Ga naar `LocalStorage`.

![Firefox Stap 4](https://user-images.githubusercontent.com/23479038/76998455-6bcdaf80-6955-11ea-8c2e-6bacef05b4d8.png "Firefox Stap 4")

### Browser

**Let op**: Dit is een definitieve stap! Als je dit hebt uitgevoerd is de data die je hebt verwijderd niet meer terug te halen.

**Chrome**

1. Druk ctrl+shift+del (Windows) of cmd+shift+back (Mac) om de `Clear browsing data` pagina in Chrome te openen.

2. Vink `Cookies and other site data` aan.

3. Veranderd het tijdsvak naar `the beginning of time` als je het alles wilt verwijderen of een ander tijdvak als je maar van bijv. alleen vandaag wilt verwijderen.

4. Klik op de knop `Clear browsing data` om alles te verwijderen.

**Firefox**

1. Druk ctrl+shift+del (Windows) of cmd+shift+back (Mac) om de `Clear All History` menu in Firefox te openen.

2. Vink `Cookies` aan.

3. Veranderd het tijdsvak naar `teverything` als je het alles wilt verwijderen of een ander tijdvak als je maar van bijv. alleen vandaag wilt verwijderen.

4. Klik op de knop `Clear Now` om alles te verwijderen.

**Safari**

1. Op de `inspector`.

- Rechtermuisklik in browser.
- Kies `Inspect Element`.

2. Ga naar de tab `Console`.

3. type `localStorage.clear()` en klik op `Enter`.

4. Restart te browser.

## Bronnen

- [LocalStorage vs Cookies - Quora](https://www.quora.com/What-are-the-pros-and-cons-of-using-an-HTML5-local-storage-vs-cookies)
- [LocalStorage vs Cookies - Medium](https://medium.com/swlh/cookies-vs-localstorage-whats-the-difference-d99f0eb09b44)
- [LocalStorage verwijderen via Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/storage/localstorage?utm_source=devtools)
- [LocalStorage verwijderen - Ghacks](https://www.ghacks.net/2015/02/05/how-to-clear-web-storage-in-your-browser-of-choice/)
- [LocalStorage verwijderen - Arcgis](https://doc.arcgis.com/en/maps-for-powerbi/get-started/clear-browser-storage.htm)
</details>