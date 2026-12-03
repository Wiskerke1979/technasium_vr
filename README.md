# Merlet Technasium VR — Kolomboormachine · V0.5

## In gebruik nemen

1. Pak de ZIP uit. Zet **`index.html` en de map `assets/` naast elkaar** in de gekozen publicatiemap van GitHub Pages. Houd de bestandsnamen en hoofdletters aan. De bestanden werken ook in een GitHub Pages-projectsubmap: alle trainingsassets gebruiken relatieve paden.
2. Selecteer in GitHub **Settings → Pages** de branch en map die je publiceert. Open daarna het door GitHub aangegeven HTTPS-adres. Er is geen buildstap nodig. V0.4 is niet aangepast.
3. **Desktop:** beweeg met WASD, houd de linkermuisknop ingedrukt en sleep om rond te kijken, en klik om een onderdeel te bedienen. Begin bij de gele bril op de werkbank. Het paneel naast de machine biedt dezelfde alternatieve oefenknoppen als V0.4.
4. **Meta Quest 2 (nog te valideren):** open de HTTPS-pagina in de Quest Browser, kies VR en gebruik de controllerstraal en trigger. Via de ronde vloermarkeringen verplaats je je tussen de oefenplekken. Richt bij het betreden van VR naar de machine. De desktopweergave is getest, maar headsetweergave, controllers, frame rate en comfort zijn **niet op fysieke Quest 2-hardware** getest.

## Foto’s en aannames

Het lokaal is gemodelleerd op basis van de 23 meegeleverde foto’s, niet op basis van een plattegrond of 3D-scan. Overgenomen herkenningspunten: de grijze vloer, systeemplafond met dubbele lichtstroken, lange witte ladekasten, gereedschapsplanken, ramen, glazen afscheidingen, staanders met noodstop, houten werkbank met blauwe bankschroeven en de CONTIMAC. De beschermkap draait om een scharnier, de bovenkap klapt open, en de ring, hendel, werkstukklem en schakelaars zijn op het model te bedienen.

- **Geschatte maatvoering:** lokaal circa 11,5 × 11 m en 3 m hoog; werkbank circa 3,05 × 0,97 m en 0,91 m hoog; machine circa 1,06 m boven het werkblad. Kamergrenzen, afstanden tussen meubelen en exacte raam- en deurmaten zijn niet opgemeten.
- **Ingevuld of vereenvoudigd:** meubels en opstelling buiten beeld, achterkanten en binnenwerk van machines, opslaginhoud, reflecties en uitzicht achter ramen. De oefenklem volgt het doel van V0.4; ze is geen exacte reconstructie van het klemgereedschap op de foto. Het trainingspaneel hoort bij de simulatie en is geen onderdeel van het gefotografeerde lokaal.
- Het model gebruikt hergebruikte eenvoudige geometrie, kleine texturen en geen realtime schaduwen. De oorspronkelijke foto’s zijn referentie, niet nodig als runtime-assets.

## Veiligheidsgrens

Dit is een oefensimulatie, geen vervanging voor instructie of toezicht. Startblokkades voor de bril, de boor en het werkstuk zijn **regels van de training**; neem niet aan dat een echte machine ze detecteert. Volg bij de echte machine het lokale protocol en de instructie van de docent.

## Derden

A‑Frame 1.6.0 wordt lokaal meegeleverd. De licentietekst staat in `assets/`.

## Desktopcontrole — Chromium 133, WebGL 2

De definitieve scène is lokaal onder een projectsubpad getest met een echte Chromium-browser via automatisering. Twaalf controles slaagden, waaronder fysieke muisklikken op bril, boor, boorkopring, klem, schakelaars, beide kappen en hendel. De volgende uitkomsten zijn geverifieerd:

- De afgespeelde boorcyclus maakt het gat zichtbaar; normaal stoppen rondt de opdracht af. Stoppen halverwege annuleert de boorbeweging en laat geen gat achter.
- Start wordt geweigerd bij een open beschermkap, een open bovenkap, ontbrekende voorbereiding of een ingedrukte noodstop. Plaatsen van de boor met gesloten beschermkap wordt geweigerd.
- Beide kappen en de noodstop stoppen een draaiende motor. Sluiten of vrijgeven start de motor niet opnieuw.
- De foutenteller en feedback veranderen bij een veiligheidsfout; een niet-vastgezette boor valt na zeven seconden; Opnieuw herstelt de beginstaat.
- WASD en muisslepen veranderen positie en kijkrichting. Werkbank, vloer, wanden, tafels, ramen en machine zijn vanuit meerdere kijkposities bekeken. Alle 243 A‑Frame-elementen zijn expliciet gesloten. Er zijn geen JavaScript- of laadfouten waargenomen.
