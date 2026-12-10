# Brama Oleśnicka — strona restauracji

Strona wizytówka restauracji z domową kuchnią w Oleśnicy (ul. Lwowska 31): strona główna z rezerwacją stolika, karta dań, przyjęcia okolicznościowe i catering. Każda podstrona prowadzi do jednej konwersji: rezerwacji, zapytania o przyjęcie albo o catering.

**Podgląd:** https://fabianadrianw.github.io/Brama-ole-nicka/

> *EN: Restaurant website (5 pages) with table booking and event/catering enquiry forms. Static HTML/CSS/JS, AI-generated food imagery (Google Flow) clearly labelled as illustrative, real photos for the interior.*

## Co jest w repo

| Plik | Co to |
|---|---|
| `index.html` | strona główna (arkusz `assets/v2.css`, skrypt `assets/v2.js`) |
| `menu.html` | karta dań (`assets/menu.css`, `assets/menu.js`) |
| `przyjecia.html`, `catering.html` | podstrony okazji z formularzami zapytań |
| `img/` | zdjęcia sali (prawdziwe) i dań (poglądowe, Google Flow), wideo hero 16:9 i 9:16 |
| `DESIGN.md` | paleta, tokeny, ruch i historia wersji |

## Rozwiązania

- Wideo w hero ładowane przez JS i pomijane przy oszczędzaniu danych i wolnym łączu; zdjęcie zostaje pod spodem
- Jednorazowa animacja bramy przy wejściu (raz na sesję, do pominięcia klikiem)
- Kontrasty tekstu sprawdzone pod WCAG AA; `prefers-reduced-motion` wyłącza animacje
