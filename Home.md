
Project pages:
https://horizoncrafts.github.io/dw-cracow-project/

## Projekt "Tomato"

https://dataworkshopclub.slack.com/archives/CG4GTUHRP/p1568191661024900?thread_ts=1568056064.023500&cid=CG4GTUHRP

Pracuję od jakiegoś czasu nad zamianą listy składników z przepisów kuchennych na listę zakupów produktów z eTesco. Zahacza o NLP, aczkolwiek sporym wyzwaniem dla mnie jest język polski tutaj. Do pracy nad tym zainspirował mnie początkowo artykuł z NYT: https://open.blogs.nytimes.com/2015/04/09/extracting-structured-data-from-recipes-using-conditional-random-fields/

Później zdałem sobie sprawę, że składniki z różnych stron muszą odnosić się do tego samegu produktu, czyli prawie jak entity linking. I tutaj trafiłem na drugi inspirujący artykuł: https://medium.com/walmartlabs/product-matching-in-ecommerce-4f19b6aebaca

## Projekt "Parliament"

### Problem

Po pobierznym zbadaniu tematu...

- Brak łatwodostępnych i czytelnych danych o pośle:
    - Profil Analityczny - na co głosował, na co nie
    - Profil Syntetyczny - z którą stroną sceny sympatyzuje; w jakie tematy się angażuje (ekonomia, społeczne, ekologia, itp)

### Inne rozwiązania

Z tego, co na szybko zbadałem, temat był atakowany ostatnio w 2015 roku. W sumie, trzeba by sprawdzić czy inicjatorzy poprzednich przedsięwzięć nie mieli od tamtego czasu wypadków, lub nie siedzą w więzieniach za podatki itp... ;)

### Dane

Inicjalne i potem regularne pobranie (scrape) danych ze stron sejmu np: 
https://www.sejm.gov.pl/Sejm8.nsf/agent.xsp?symbol=posglos&NrKadencji=8

Dane mogą być odkładane na git do csv, lub bazy danych, może BQ?

Extra: wystawić te dane przez API.

### Data Science

- Przede wszystkim, możliwość zobaczenia detalicznej informacji o głosowaniach posłów. W jakich tematach się udziela, itp. Wizualizacje.
- zmierzona przynależność posłów do ugrupowania
- ocena poglądów posła, np na podstawie tego kiedy głosował przeciwnie do swojego ugrupowania, lub dziwnie zniknął (oddał głos w poprzedzającym i następnym głosowaniu, ale w problematycznej sprawie nie) itp
- Wykrywanie tematów "trudnych", czyli kiedy posłowie nagle zniknęli na chwilę, lub wstrzymali się.

### ML

- NLP: klasyfikacja tematów głosowania. Prawo-lewo, konserwatywne-liberalne; ekonomia-ekologia-społeczne-systemowe-zdrowie-edukacja etc.
- którzy posłowie prawdopodobnie opuszczą szeregi swojej partii?
- do której partii dołączą?
- jak będą głosować - robimy to dla zabawy/nauki - porażka mile widziana (mam na myśli nasz projekt, przecież nie to co się dzieje w Parlamencie...)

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