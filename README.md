# Meldkamerspel Credits Totalen

Een onofficieel userscript voor **meldkamerspel.com** dat boven de meldingenlijst live credit-totalen toont en inzetten waar je zelf aan deelneemt blauw markeert.

## Voorbeeld

![Meldkamerspel Credits Totalen](docs/voorbeeld.jpg)

## Wat toont het?

Het dashboard toont:

- 🏠 Eigen open
- 👥 Team open
- 🎉 Event open
- 🏠 Eigen deelname
- 👤 Team deelname
- 🎉 Event deelname
- 👁 Zichtbaar — totaal van de meldingen die na je huidige filters daadwerkelijk zichtbaar zijn
- 🔵 Blauwe markering — inzetten waar je zelf al aan deelneemt krijgen een blauwe linkerband en subtiele blauwe achtergrond

De bedragen zijn gebaseerd op de gemiddelde credits van de inzet en zijn dus een indicatie, geen gegarandeerde uiteindelijke uitbetaling.

## Vereisten

- Een userscript-manager zoals **Tampermonkey**
- **LSSM is niet vereist**
- Het script is wel compatibel met LSSM en reageert op zichtbaarheid/filtering in de meldingenlijst

## Installatie

1. Installeer Tampermonkey in je browser.
2. Open [`meldkamerspel-credits-totalen.user.js`](https://raw.githubusercontent.com/CrazyHenk44/meldkamerspel-credits-totalen/main/meldkamerspel-credits-totalen.user.js).
3. Tampermonkey vraagt of je het script wilt installeren. Kies **Installeren**.
4. Herlaad `https://www.meldkamerspel.com/`.

Daarna verschijnt het credit-overzicht boven je meldingenlijst.

Lukt dat niet, maak dan in Tampermonkey een nieuw script, vervang de inhoud door die van `meldkamerspel-credits-totalen.user.js` en sla op. Je moet dan wel zelf bijwerken.

## Updaten

Tampermonkey controleert zelf op nieuwe versies als je het script via de link hierboven hebt geïnstalleerd. Bijwerken met de hand kan ook: open de link opnieuw en kies **Bijwerken**.

Heb je het script eerder gekopieerd en geplakt? Installeer het dan één keer opnieuw via de link en verwijder de oude versie in Tampermonkey. Daarna gaat het bijwerken vanzelf.

## Compatibiliteit

Het script leest informatie uit de DOM van Meldkamerspel. Als Meldkamerspel de structuur van de meldingenlijst wijzigt, kan het script tijdelijk niet meer correct werken.

LSSM is niet nodig, maar het script kan naast LSSM gebruikt worden.

## Disclaimer

Dit is een **onofficieel community-userscript**.

Het project is niet verbonden aan, goedgekeurd door of onderhouden door Meldkamerspel, XYRALITY of LSS-Manager.

## Licentie

MIT. Je mag de code gebruiken, kopiëren, aanpassen, publiceren, distribueren en er eigen versies van maken, zolang de MIT-licentietekst behouden blijft.
