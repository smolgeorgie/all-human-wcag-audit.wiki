Link: 
https://www.dutchdefencepress.com

# ⛯ Lightroom Accessibility
* Run de test en maak een screenshot van de score en zet deze in de Wiki
* Bekijk het Lighthouse rapport en documenteer de problemen en de goede uitkomsten van de test in de Wiki.
* Schrijf bij elke onderdeel in je eigen woorden wat het betekent.
* Schrijf bij de problemen hoe je dit in code zou kunnen oplossen.

## 🪖 Dutch Defence Press Test

![Schermafbeelding 2023-10-16 114025](https://github.com/smolgeorgie/all-human-wcag-audit/assets/144005439/b3bebda2-709b-49bf-a87f-0ffe6435dd29)

![Schermafbeelding 2023-10-16 114056](https://github.com/smolgeorgie/all-human-wcag-audit/assets/144005439/7c3e70a8-e47f-478a-bf9a-f66c52f734c9)

## 🔎 Dutch Defence Press Analyse

In de bijbehorende screenshots, komt het sterk naar voren dat er een aantal elementen mist die de website leesbaar maken, vooral voor toegankelijkheid richting slechtzienden/blinden. 


### ❗ Probleem 1
De eerste melding gaat over alternatieve teksten bij afbeeldingen. Alternatieve teksten zorgen ervoor dat een blinde dit opgelezen krijgt wanneer de afbeelding ''gelezen'' wordt door een screenreader. Dit geeft namelijk een korte beschrijving waar de afbeelding over gaat. 

De oplossing:
```html 
<img src="https://www.dutchdefencepress.com/wp-content/uploads/2021/11/Gearpoint-groot-aug2021-1.jpg" alt="Military gear and equipment on display at Gearpoint">
```

### ❗ Probleem 2 
De tweede melding gaat over dat er geen namen bij de linken zijn die uitleggen waar de link naartoe gaat. Het wordt gelezen als een >a< element, maar niet wat het inhoud en waar het je naartoe stuurt. 

De oplossing:
```html
<a href="https://www.example.com" title="Clickable Gearpoint button">Gearpoint</a>
```

### ❗ Probleem 3
De derde melding gaat over dat de kleuren wellicht botsen voor mensen die kleurenblind zijn. Het contrast klopt niet. 

De oplossing: 
https://coolors.co


# 📖 Manual Testing

* Lees de handmatige checks die in het Lighthouse rapport worden genoemd
* Vergelijk de lijst met de checklist van de A11Y Project checklist. Je zult dan zien dat hier (ongeveer) dezelfde checks staan maar dan anders georganiseerd
* Begin met het testen van de website met je keyboard, zoals beschreven in het artikel "How To Do an Accessibility Review - Start with the keyboard"
* Test de website met een screenreader, zoals beschreven in het artikel "How To Do an Accessibility Review - Try it with a screen reader"
* Test de interactive elements en headings and landmarks van de website, zoals beschreven in het artikel "How To Do an Accessibility Review"
* Documenteer je bevindingen in de Wiki

## 🆚 Vergelijking Lighthouse - A11Y 

## ⌨️ Keyboard Test
Tijdens de Keyboard Test kwam ik erachter dat de website goed in elkaar zat. Op elke tap liet hij elk kopje en tekstje zien en alles liep in een logische volgorde. Ik heb geen gaten gezien of tegengekomen en ook geen problemen verder. 

## 👓 Screenreader Test
De screenreader test liep wat chaotisch. Alle vakjes, waar je ook met je tab overheen gaat, leest hij op, totdat je op main komt. Daar staan er redelijk veel plaatjes zonder een alt-tekst, wat gaat botsen met de screenreader. Het leest het niet op wat het is en waar het naartoe gaat. Het navigeert naar een andere webpagina en/of website, maar vertelt niet dat het bijvoorbeeld klikbaar is en waar het naartoe leidt. Het bevat aria labels bij sommige elementen dus dat is een pluspunt. Voor de rest staat de DOM van de website ook goed. 

Dus: de links/images worden niet opgelezen door de screenreader dus voor mensen die screenreaders gebruiken is er een gedeelte van de site dat niet word opgelezen waardoor er veel informatie verloren gaat

## 🖱️ Interactive Elements, Heading and Landmarks Test
De website bestaat vooral uit clickable ''images'' die een persoon doorstuurt naar een nieuwe pagina of website van bijvoorbeeld sponsoren. Deze afbeeldingen hebben geen alt tekst, dus een blinde zou niet goed geleid kunnen worden naar de webpagina of website. Het is totaal onzichtbaar. Andere clickable images hebben wel titels, maar is het niet duidelijk dat ze klikbaar zijn. Je ziet wel in de code dat het gelinkt is, maar voor een blinde kan het bijzonder vervelend zijn omdat het twee keer de complete link is. 
Voor de rest staan de headings niet heel lekker aangegeven, vanwege de hoeveelheid plaatjes. Het is rommelig en onduidelijk.
De volgorde van headings kloppen, dus de heading hiërarchie klopt.
Het bevat alleen een nav element en dus kan je niet direct springen naar de main section of footer section voor mensen die screenreaders gebruiken.

