# kimhoyberg.com

Statisk side udgivet med GitHub Pages fra standardgrenen. Indholdet står i `index.html`. Kommunikér med ejeren på dansk.

## Hold alt i sync ved hver ændring

Når indhold, tekst eller udseende på forsiden ændres, så opdatér i samme commit alt, der gengiver det:

- **`index.html`**: synlig tekst, `<meta name="description">`, `og:description`, `og:image:alt` og JSON-LD (`Person`, `email`, `sameAs`, `subjectOf` med alle projekter).
- **`llms.txt`**: samme indhold som siden i Markdown (titel, e-mail, links og alle projekter). Den må gerne være lidt mere detaljeret end siden.
- **`og.png`** (1200×630): delingsbilledet skal ligne siden (samme overskrift, skrifttyper og farver). Lav det med Playwright ud fra en HTML-fil, der bruger skrifttyperne i `fonts/`.
- **`404.html`**: samme CSS/stil som forsiden. Skrifttypestier skal være absolutte (`/fonts/...`).
- **Datoen "Opdateret"**: sæt den til dags dato i bunden af `index.html` (`<time datetime>` og tekst), i `llms.txt` og som `lastmod` i `sitemap.xml`.
- **`fonts/`**: kun de skrifttyper, der faktisk bruges, med licensfiler (`OFL.txt` til Inter, `OFL-plex-mono.txt` til IBM Plex Mono).

Første skærm på computer (`.fold`: titel, mail og første projekt) er mindst `100svh` høj (det synlige område), og indholdet står i bunden med 2rem luft under. Luften over titlen tilpasser sig, så alt til og med første projekt lige kan være på én skærm, og projekt to begynder under kanten. Første projekt skal derfor altid ligge inde i `.fold`.

På mobil (under 40rem) er første skærm kun titel og mail: titlen står midt på det synlige område (`100svh`), stregen ses 1.5rem over bunden, og første projekt er skjult under kanten.

På iPhone er alt rykket .875rem op med samme afstande (`@supports (-webkit-touch-callout: none)`), så første projekts titel lige er dækket af Safaris søgefelt. Målt på 390×844: siden begynder 47px nede, `svh` er 699, `lvh` er 738, og søgefeltet ligger 763-809px nede på skærmen. Safari viser også siden under søgefeltet, så den første linje af projektteksten kan anes helt i bunden.

Tjek siden med et screenshot på computer (1280 px) og mobil (390 px), før du pusher.

## Udgivelse

Udkast og eksperimenter laves i en separat fil eller gren og kommer først på standardgrenen, når ejeren siger god for det. Filer i roden bliver offentlige på kimhoyberg.com.
