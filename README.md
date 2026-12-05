# Mehr-e-Sukhan

Lafzon mein roshni — Mohd Sohail Baig ke liye Urdu aur Roman Urdu poetry app.

## Chalaayein
GitHub Pages par main branch / root se deploy karein. Koi build, framework, API key ya paid service nahin.

## Andar kya hai
- 80 source-checked classic ashaar: 34 Aala Hazrat (Hadaiq-e-Bakhshish, Alahazrat.net), 36 Iqbal aur 10 Khwaja Meer Dard (Rekhta). Ghair-yaqeeni nisbat nahin.
- Urdu Nastaliq + Roman Urdu, saada mafhoom aur English maani; har card par source.
- Meri Shayari: apna Urdu/Roman kalaam, tags, takhallus, edit/delete, localStorage. JSON backup/import. Browser data mitne se pehle backup zaroor lein. Import existing kalaam ko merge karta hai.
- Nayi rachna: offline local template engine. 225 Urdu/Roman word pairs aur 8 bilingual rhyme/radif templates. Kisi haqiqi shaair se nisbat nahin; behr guarantee nahin.
- PNG square/story cards, favorites, daily sher, daily writing exercise, random sher, Mushaira mode.
- Glossary, fann, tareekh, Iqbal concepts, Aala Hazrat literary contribution, practical writing guide.
- PWA service worker: pehli successful load ke baad offline. Android par browser ke Install/Add to Home Screen se; install prompt browser ke rules par depend karta hai.

## Data aur privacy
Own kalaam sirf isi browser mein hai. Koi analytics ya backend nahin. WhatsApp share aap ki marzi par. No hadith quotes, no persons imagery.

## Maakhaz
https://www.rekhta.org/poets/allama-iqbal/couplets?lang=ur
https://www.rekhta.org/poets/allama-iqbal/profile
https://alahazrat.net/naat-lyrics/zahe-izzato-aetala-e-muhammad/
https://alahazrat.net/personalities/
Roman transliteration, meaning aur English sense translation editorial madad hain. Iqbal ke collection/page numbers claim nahin kiye.

## Font
Noto Nastaliq Urdu WOFF2 (159369 bytes) base64 @font-face mein index.html ke andar committed hai; runtime par external font fetch nahin. Copyright 2022 The Noto Project Authors. SIL OFL 1.1, OFL.txt dekhein.

## Maintenance
index.html app aur content; sw.js cache. Update ke waqt CACHE version badlein taake purana offline snapshot replace ho. manifest.webmanifest, icon.svg aur 192/512px PNG install assets hain.

Mazeed classic maakhaz:
https://alahazrat.net/naat-lyrics/chamak-tujhse-paate-hain-sab-paane-waale/
https://alahazrat.net/naat-lyrics/sarwar-kahoon-ke-malik-o-maula-kahoon-tujhe/
https://alahazrat.net/naat-lyrics/kiske-jalway-ki-jhalak-he-ye-ujala-kya-he/
https://www.rekhta.org/poets/khwaja-meer-dard/couplets?lang=ur
