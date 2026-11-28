# Vad byggs i Sollentuna?

En enkel sida som listar pågående detaljplaner i Sollentuna, sorterade per kommundel, med länkar till respektive plan hos kommunen.

Sidan: https://gurrevonrolf-lang.github.io/vad-byggs-sollentuna/

## Källa

Listan bygger på kommunens sida [Pågående detaljplaner](https://www.sollentuna.se/bygga-bo--miljo/stadsutveckling/Om-detaljplaner/detaljplaner-i-sollentuna/) (uppdaterad 23 november 2026). Länkarna går till respektive plan på sollentuna.projects.se.

Detta är en oberoende sajt och inte kommunens. Handlingar, tidplaner och aktuell status finns alltid hos kommunen.

## Uppdatera listan

Listan ligger i `index.html` i objektet `DATA`. Varje kommundel har en `plans`-lista med `[namn, id]`, där id är siffran efter `Site=` i kommunens länk. Lägg till, ta bort eller ändra rader där och committa.

Om en plan är klar eller ny på kommunens sida: ändra motsvarande rad. Kontrollera alltid mot kommunens sida före publicering.
