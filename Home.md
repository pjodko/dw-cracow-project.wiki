
## Projekt "Tomato"

## Projekt "Sejm"

Z tego, co na szybko zbadałem, temat był atakowany ostatnio w 2015 roku. W sumie, trzeba by sprawdzić czy inicjatorzy poprzednich przedsięwzięć nie mieli od tamtego czasu wypadków, lub nie siedzą w więzieniach za podatki itp... ;)

### Dane

Inicjalne i potem regularne pobranie (scrape) danych ze stron sejmu np: 
https://www.sejm.gov.pl/Sejm8.nsf/agent.xsp?symbol=posglos&NrKadencji=8

Dane mogą być odkładane na git do csv, lub bazy danych, może BQ?

### Raporty

Przede wszystkim możliwość zobaczenia detalicznej informacji o głosowaniach posłów. Wizualizacje.

### Analiza

- zmierzona przynależność posłów do ugrupowania
- ocena poglądów posła, np na podstawie tego kiedy głosował przeciwnie do swojego ugrupowania, lub dziwnie zniknął (oddał głos w poprzedzającym i następnym głosowaniu, ale w problematycznej sprawie nie) itp

### ML

- NLP: klasyfikacja tematów głosowania. Prawo-lewo, konserwatywne-liberalne.
- którzy posłowie prawdopodobnie opuszczą szeregi swojej partii?
- do której partii dołączą?
- jak będą głosować - robimy to dla zabawy/nauki - porażka mile widziana

### Linki

http://smarterpoland.pl/index.php/2015/09/jak-oni-glosowali-mini-data-hackaton-26-09-2015/
https://mojepanstwo.pl

trochę kodu, ale w R:
https://github.com/mi2-warsaw/sejmRP/tree/master/sejmRP

Analizy, wizualizacje:
https://marcinciura.wordpress.com/2015/07/01/the-vector-space-of-the-polish-parliament-in-pictures/
https://biokompost.wordpress.com/2011/10/01/statystyczna-mapa-sejmu/

Dyskusja o API (-7 lat):
https://www.wykop.pl/link/810505/api-polskiego-sejmu/
https://www.spidersweb.pl/2015/01/parlament-aplikacja.html

