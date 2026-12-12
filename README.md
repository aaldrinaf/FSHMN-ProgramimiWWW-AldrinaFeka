# JavaXI - Katalogu i aktiviteteve

## Çfarë realizova

Realizova një aplikacion React me Vite që shfaq tetë aktivitete nga `src/data.js`.
Aplikacioni përmban komponentët `App`, `FilterBar` dhe `ActivityCard`.
Kërkimi është një input i kontrolluar me `useState` dhe filtron aktivitetet sipas
titullit dhe kategorisë. Renditja shfaq numrin e rezultateve, përdor `key={activity.id}`
dhe tregon një gjendje bosh kur nuk ka përputhje.

## Hapat e hapjes

Nga folderi `JavaXI/`:

```sh
npm install
npm run dev
```

Hapni adresën që shfaq Vite në terminal.

## Hyrje dhe rezultate të pritura

- Nisja e aplikacionit: shfaqen tetë aktivitete.
- Kërkimi `POSTER`: pritet një kartë me "Poster me tipografi".
- Kërkimi `zzzz`: pritet mesazhi "Nuk u gjet asnjë aktivitet."

## Testet e kryera

| Hyrja | Rezultati i pritur | Rezultati i marrë |
|---|---|---|
| Asnjë tekst | Tetë aktivitete | Tetë karta |
| `POSTER` | Një kartë | Poster me tipografi |
| `zzzz` | Gjendje bosh | Mesazhi i gjendjes bosh |

## Reflektimi

Ky projekt më ndihmoi të kuptoj dallimin ndërmjet props dhe state: props përdoren për
të dërguar të dhënat te komponentët fëmijë, ndërsa state ruan tekstin e kërkimit dhe
ndryshon rezultatin gjatë render-it.

## AI dhe burimet

U përdor Copilot si ndihmë për strukturën e komponentëve, implementimin e filtrimit dhe
organizimin e README.md. Kodi u kontrollua dhe u testua në projekt.
