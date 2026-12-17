LETISKO BRATISLAVA (BTS) – INŠTALOVATEĽNÁ APLIKÁCIA (PWA)

Obsah balíka: index.html, manifest.webmanifest, sw.js, icons/

1) NASADENIE (jednorazovo)
Nahrajte celý obsah balíka na akýkoľvek hosting s HTTPS, napríklad GitHub Pages, Netlify, Cloudflare Pages alebo vlastný web. Súbory musia byť v jednom priečinku. Na lokálne vyskúšanie stačí: python3 -m http.server a otvoriť http://localhost:8000.
Bez HTTPS (napríklad po otvorení súboru z disku) sa aplikácia zobrazí, ale nedá sa nainštalovať a nefunguje offline.

2) INŠTALÁCIA NA TELEFÓNE
Android (Chrome): otvorte adresu aplikácie, ťuknite na menu (tri bodky) a Inštalovať aplikáciu (alebo Pridať na plochu).
iPhone (Safari): otvorte adresu, ťuknite na Zdieľať a Pridať na plochu.
Po inštalácii sa aplikácia spúšťa z ikony na celú obrazovku a základné obrazovky fungujú aj offline.

3) AKTUALIZÁCIA ÚDAJOV
Údaje o letoch sú statická snímka z bts.aero (17. 12. 2026). Upravte polia D (odlety) a A (prílety) v súbore index.html. Po zmene zvýšte verziu V v súbore sw.js (napríklad bts-v2), aby si telefóny načítali novú verziu.

Poznámka: odkazy na bts.aero a telefónne čísla vyžadujú internet resp. volanie.
