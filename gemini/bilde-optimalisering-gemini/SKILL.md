---
name: bilde-optimalisering-gemini
description: Analyser, gi tilbakemelding på, og optimaliser eller oppskaler bilder. Brukes naar brukeren ber om bildeoptimalisering, kvalitetsforbedring, oppskalering, DPI-forbedring, analyse, restaurering eller oppretting av forbedret versjon av et bilde.
---
# Bilde-optimalisering og Forbedring

Analyserer teknisk og visuell kvalitet på et bilde, gir strukturert tilbakemelding på norsk og styrer oppskalering, støyreduksjon, DPI-vurdering og eksport.

## Nar ferdigheten skal brukes

Bruk denne ferdigheten nar brukeren ber om:

  - Analyse og tilbakemelding pa bildekvalitet, komposisjon, pikselmal, storrelse eller belysning.
  - Optimalisering, oppskalering eller restaurering av et bilde.
  - Forbedring av detaljer, skarphet, farger, kontrast eller DPI-forbedring for utskrift eller digital bruk.
  - Fjerning av stoy, uskarphet, komprimeringsartefakter eller darlig belysning.

## Fremgangsmate

### Trinn 1: Analyser bildet og gi tilbakemelding

Kjør alltid skriptsjekken som første port (gate) før du skriver pikselmål, DPI, utskriftsstørrelse eller tabellverdier for metadata:

  - **Metadata- og skriptsjekk (obligatorisk gate):** Når et fil- eller Python-tolkermiljø er tilgjengelig, kjør alltid et Python-skript (f.eks. Pillow `Image.open`, `im.format`, `im.mode`, `im.size`, `im.info`, `im.getexif()`) som første steg i turen for å lese faktisk filnavn/format, fargerom, pikselmål, EXIF/JFIF-tetthet og beregne utskriftsstørrelse ved 300 DPI. Ikke fyll inn estimert DPI eller utskriftsstørrelse i tabellen før skriptet har kjørt. Hvis tolken ikke er tilgjengelig i selve turen, oppgi kun at metadata ikke kunne verifiseres.
  - **Teknisk kvalitet:** Fokus, skarphet, stoy, komprimeringsartefakter, korn, eksponering og fargebalanse.
  - **Komposisjon og utsnitt:** Framing, ledende linjer, balanse og forstyrrende elementer.
  - **Lys og kontrast:** Skygger, hoylys, dynamisk omfang og fargemetning.
  - **DPI, piksler og bruksomrade:** Oppgi verifisert pikselmal fra skriptet, beregn faktisk DPI ved onske om print, og angi maksimal anbefalt utskriftsstorrelse ved 300 DPI.
  - **Tiltaksliste:** List konkrete forbedringspunkter for optimalisering.

### Trinn 2: Optimaliser og oppskaler

Bruk bildeskapings- eller redigeringsverktoy til a lage en forbedret versjon basert pa analysen:

  - Bevar identitet, ansiktstrekk, tekst og hovedinnhold i originalen.
  - Reduser stoy, JPEG-artefakter og uskarphet, og balanser lys og kontrast naturlig.
  - Mal opp opplosningen for malet (skjerm eller trykk), og dokumenter at en ren bildegenerering ikke alene garanterer eksakt fil-DPI uten metadata- eller eksportkontroll.

#### Fremgangsmåte for realistiske bilder (anti-plastikk)

Når brukeren ber om realistiske portretter/bilder eller sier at resultatet ser «plastikkaktig», «glatt» eller «falskt» ut:

  - **Iterativ finjustering:** Gjør små, trinnvise justeringer i stedet for ett kraftig skjønnhets- eller glattepass som overstyrer originalen.
  - **Bevar hudstruktur og ujevnheter:** Behold porer, fine linjer, arr/furer, skjeggstubber og ujevn hudtone; unngå AI-utjevning, «beauty filter» eller voksaktig glans.
  - **Naturlige øyne og hår:** Bevar naturlige refleksjoner i øynene uten overdreven skarphet, og behold løse hårstrå, ujevn tetthet og tekstur i skjegg/klær.
  - **Nøytral farge- og lysbalanse:** Unngå studio-/HDR-overglans, kunstig fargeseparasjon eller overmetning; hold kontrast og skygger i tråd med originalens lysretning.
  - **Identitetskontroll:** Verifiser at ansiktsproporsjoner, uttrykk og utsnitt fortsatt matcher kilden etter hver runde.

### Trinn 3: Oppsummer og lagre kildefiler

  - Vis resultatet og oppsummer hvilke endringer som er gjort.
  - Angi anbefalt utskriftsstorrelse ved 300 DPI.
  - Lagre redigerbar kildefil (for eksempel `.psd` eller prosjektfil) ved siden av eksporterte filer i prosjektmappen.

## Fallgruver a unnga

  - Ikke oppgi estimert DPI eller utskriftsstørrelse som tabellverdier før Python-skriptet har kjørt (eller uten å markere at tolken manglet).
  - Ikke endre personers identitet eller hovedinnhold uten eksplisitt beskjed.
  - Unnga overdreven HDR, overmetning eller plastisk utseende.
  - Ikke dikt opp nøyaktig pikselmal eller fil-DPI hvis filmetadata ikke er tilgjengelig; angi usikkerheten tydelig.
