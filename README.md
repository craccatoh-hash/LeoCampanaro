# craccatoh.github.io

Sito personale statico per GitHub Pages.

## Aggiungere un'esperienza

In `index.html` copia un blocco `<div class="xp-row">…</div>` e cambia nome, badge e link della prova.

- Badge: `badge-owner`, `badge-admin`, `badge-manager`, `badge-gestore`, `badge-mod`, `badge-helper`, `badge-dev`, `badge-ss`, `badge-staff`
- Icona delle righe Minecraft: `assets/minecraft.png`
- Senza prova: usa il `<button … disabled>` al posto del link
- Aggiorna il numero in `xp-count` accanto al titolo della sezione
- I filtri si basano sul testo del badge (regole in `script.js`)

## Dopo una modifica

Cambia `CACHE_NAME` in `sw.js` per svuotare la vecchia cache.
