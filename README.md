# PluckSnap

**Een glasplaat vol foto's, in één keer gescand.**

PluckSnap haalt losse foto's uit een scan van de glasplaat van je scanner. Leg
meerdere foto's tegelijk neer en scan de hele plaat vanuit PluckSnap, of sleep
een scan die je al hebt erin. Elke foto komt er los, recht en goed om uit. Alles gebeurt op je
eigen computer.

**[Download PluckSnap voor Windows](https://plucksnap.section-labs.nl)** · gratis, geen account nodig

![Een scan met zes foto's in PluckSnap, met een kader om elke gevonden foto](assets/scan.png)

---

## Zo werkt het

1. **Neerleggen en scannen.** Leg zoveel foto's op de glasplaat als er passen en
   klik in PluckSnap op *Scan*. Of laat PluckSnap doorlopend scannen terwijl jij
   de foto's omlegt.
2. **Rechtzetten.** PluckSnap zoekt de foto's, zet scheve
   foto's recht en draait foto's die op hun kop of op hun kant liggen. Twijfelt de
   app hoe een foto ligt, dan vraagt hij je even te kijken. Heb je al scans? Sleep
   ze in PluckSnap.
3. **Nakijken en opslaan.** Je ziet de scan groot, met een kader om elke foto.
   Klopt het, dan slaat PluckSnap elke foto op als los bestand.

## Wat PluckSnap voor je doet

- **Kaders zelf bijstellen:** zit een kader net niet goed, dan stel je het met de
  hand bij, ook bij een scheve foto.
- **Eerst zien, dan opslaan:** met de muis boven een kader zie je hoe de foto
  eruit komt. Met een klik krijg je een groot voorbeeld, ook op ware grootte.
- **Per foto jouw keuze:** draai een foto, laat hem weg of geef hem een eigen
  bestandsnaam.
- **Elke foto een eigen PNG:** scan je in 16 bit, dan blijft de foto 16 bit.
- **Leest** scans in JPEG, PNG, TIFF, BMP en WebP.
- **Scannen vanuit de app:** met één klik, of doorlopend: om de zoveel seconden
  een nieuwe scan, zodat jij alleen de foto's hoeft om te leggen.
- **Gebied zoeken:** is een foto niet gevonden, trek er dan een vak omheen en
  PluckSnap bakent hem precies af.
- **Per pagina goedkeuren:** alleen goedgekeurde pagina's gaan mee bij het
  opslaan; je werk bewaar je als project.

## Tips voor een goede scan

- Laat **een vinger breed ruimte** tussen de foto's.
- Hebben je foto's een **witte rand**, leg dan zwart papier erachter.

---

## Installeren

Haal de nieuwste versie op bij [Releases](../../releases) of op
[plucksnap.section-labs.nl](https://plucksnap.section-labs.nl). PluckSnap is er
alleen voor Windows; het installatiebestand is ongeveer 115 MB.

PluckSnap is nog niet ondertekend met een codecertificaat. Windows waarschuwt
daarom bij het installeren. Verschijnt er een blauw scherm met *Windows heeft uw
pc beschermd*, klik dan op **Meer informatie** en daarna op **Toch uitvoeren**.
Meer uitleg staat op [de website](https://plucksnap.section-labs.nl/#download).

PluckSnap werkt zichzelf nog niet bij. Een nieuwe versie haal je hier.

---

## Je foto's blijven bij jou

De app haalt niets op en verstuurt alleen feedback die je zelf verstuurt. Geen
account, geen cloud. De modellen die herkennen hoe een foto ligt en waar hij
ophoudt, zitten in het installatiebestand en draaien op je eigen computer.
Zie de [privacyverklaring](https://plucksnap.section-labs.nl/privacy.html).

## Bronnen

Het herkennen van de stand van een foto gebeurt met het model
[deep-image-orientation-detection](https://github.com/duartebarbosadev/deep-image-orientation-detection)
van Duarte Barbosa, onder de MIT-licentie. Het afbakenen bij Gebied zoeken
gebeurt met [MobileSAM](https://github.com/ChaoningZhang/MobileSAM) van Chaoning
Zhang e.a. en de maskerdecoder van
[Segment Anything](https://github.com/facebookresearch/segment-anything) van Meta
AI Research, in de ONNX-versie van
[Viet-Anh Nguyen](https://huggingface.co/vietanhdev/segment-anything-onnx-models),
alle onder de Apache-2.0-licentie.

---

## Over deze repository

Hier staan de uitgebrachte versies en de website van PluckSnap. De broncode is
niet openbaar.

---

Section Labs · [section-labs.nl](https://section-labs.nl) · info@section-labs.nl
