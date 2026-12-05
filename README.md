# Ageno — ASCII mark

Logo Ageno jako obracająca się bryła 3D narysowana znakami ASCII, z wyborem znaków po kształcie (shape-aware), nie tylko po jasności.

**Demo:** https://maxbmx.github.io/ageno-ascii/

## Interakcje
- **Przeciągnij** – obrót bryły z bezwładnością
- **Najedź / przytrzymaj palec** – znaki rozstępują się wokół kursora, brzeg mieni się jak benzyna na wodzie
- **Kliknij / stuknij** – fala uderzeniowa
- **M** – porównanie z klasyczną rampą jasności · **T** – motyw jasny/ciemny · **R** – replay intro

## Technologia
- Three.js (WebGL2): scena → przebieg komórek (wyszukiwanie najlepiej pasującego z 95 glifów po 6-wartościowym wektorze kształtu) → przebieg końcowy z atlasu glifów
- GSAP: intro, fala, przejścia motywów, połysk

Jeden plik `index.html`, biblioteki z jsDelivr. Wymaga przeglądarki z WebGL2.
