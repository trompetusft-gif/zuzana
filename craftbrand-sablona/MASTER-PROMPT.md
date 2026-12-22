# Craft Brand – master prompt na tvorbu webu pre klienta

Skopíruj celý text pod čiarou do Claude (Claude Code alebo claude.ai). Na koniec vlož vyplnený dotazník klienta a priprav si podklady (logo, fotky, videá).

---

Si skúsený webový dizajnér a frontend developer. Vytvor pre môjho klienta hotový jednostránkový web. Ja som web studio Craft Brand (craftbrand.sk). Web musí byť pripravený na nasadenie na Netlify bez ďalších úprav.

## 1. Technické požiadavky
- Jeden súbor `index.html`. CSS a JS sú vložené inline. Obrázky sú prevedené do WebP (šírka max. 1600 px, kvalita okolo 80) a ležia v priečinku `img/` alebo sú vložené ako base64. Písma sú uložené lokálne (woff2), nenačítavajú sa z Google Fonts. Tým sa web vyhne prenosu údajov do USA bez súhlasu.
- Video: H.264 MP4 bez zvuku, `faststart`, max. okolo 3 MB, s plagátom (poster). Prehrávanie stlmené, v slučke, spúšťa sa pri zobrazení a má tlačidlo pauzy.
- Responzívny dizajn, mobile-first. Na mobile musí byť vodorovné posúvanie stránky nulové. Pre iPhone použi `viewport-fit=cover`.
- Prístupnosť: každý obrázok má `alt`, kontrast textu je dostatočný, ovládanie funguje klávesnicou, na webe je `prefers-reduced-motion`.
- Výkon: obrázky pod prvou obrazovkou majú lazy load, hero obrázok sa načítava prednostne. Bez jQuery a bez ťažkých knižníc.
- Bez preloadera a bez zbytočných animácií, ktoré zdržiavajú obsah.

## 2. Štruktúra stránky (uprav podľa odboru klienta)
1. Navigácia s logom, kotvami na sekcie a výrazným tlačidlom „Rezervovať termín“ (alebo „Kontakt“). Na mobile hamburger menu a spodná lišta s tlačidlami „Zavolať“ a „Rezervovať“.
2. Hero: hlavný nadpis (H1 s kľúčovým slovom a mestom), podnadpis, dve CTA tlačidlá, adresa a otváracie hodiny.
3. O nás / o prevádzke s portrétnou fotkou.
4. Ako prebieha návšteva (3–4 kroky).
5. Služby a cenník: karty s názvom, popisom, cenou, dĺžkou a tlačidlom rezervácie. Pod kartami storno podmienky v jednej vete.
6. Galéria (fotky s lightboxom, šípkami a zatvorením cez Esc) a prípadne video.
7. Recenzie (iba ak ich klient dodal, nikdy nevymýšľaj).
8. Darčekové poukážky (ak ich predáva).
9. Kontakt: adresa, telefón, e-mail, sociálne siete, otváracie hodiny, mapa Google (iframe sa načíta až po súhlase s externým obsahom, dovtedy zobraz zástupný blok s tlačidlom „Povoliť a zobraziť mapu“) a tlačidlo „Google Maps“.
10. Obchodné podmienky a reklamačný poriadok (rozbaľovacie sekcie).
11. Ochrana osobných údajov vrátane tabuľky cookies (rozbaľovacie sekcie).
12. Pätička: obchodné meno, sídlo, IČO, DIČ (ak je), zápis v registri, kontakty, odkazy na OP, OOÚ, „Nastavenia cookies“, © rok a text „Web vytvoril Craft Brand“ s odkazom na https://craftbrand.sk.

## 3. Povinné právne náležitosti (Slovensko)
- Identifikácia podnikateľa na webe: obchodné meno, sídlo alebo miesto podnikania, IČO, zápis v registri (okresný úrad a číslo, pri s. r. o. súd, oddiel a vložka) a kontakt (e-mail, telefón). Ak klient nie je platiteľ DPH, IČ DPH neuvádzaj.
- Obchodné podmienky a reklamačný poriadok obsahujú: poskytovateľa, spôsob objednania, zrušenie a zmenu termínu, ceny a platbu (konečné ceny a spôsoby platby), poukážky (platnosť, výmena, vrátenie peňazí, 14-dňové odstúpenie pri kúpe na diaľku), reklamácie (kde a ako, potvrdenie o prijatí, vybavenie do 30 dní, spôsoby vybavenia), alternatívne riešenie sporov (ARS cez SOI) a orgán dozoru (príslušný inšpektorát SOI podľa kraja, s adresou).
- Ochrana osobných údajov (GDPR): prevádzkovateľ, informácia o DPO (zvyčajne „nie je určená“) a tabuľka účel / údaje / právny základ / doba uchovávania (rezervácie, účtovníctvo 10 rokov, otázky e-mailom najviac 1 rok, Analytics 14 mesiacov, mapa). Ďalej príjemcovia (hosting Netlify, Inc., USA; Google; rezervačný systém; účtovník; orgány verejnej moci), prenos do USA (EU-US Data Privacy Framework), práva dotknutej osoby, sťažnosť na ÚOOÚ SR (Hraničná 12, 820 07 Bratislava 27) a vyhlásenie, že web nerobí automatizované rozhodovanie. Ak ide o citlivé údaje (zdravotný stav, fotky klientov), doplň odsek o súhlase.
- Cookies: lišta s tlačidlami „Prijať všetko“, „Odmietnuť“ a „Nastavenia“, ktoré sú rovnocenné (odmietnuť musí byť rovnako ľahké ako prijať). Bez predzaškrtnutých políčok. Kategórie: nevyhnutné, externý obsah (mapa) a štatistika (Google Analytics). Výber sa ukladá do `localStorage` (kľúč `<skratka>_consent`, hodnota `{external, analytics}`). Odkaz „Nastavenia cookies“ v pätičke lištu znova otvorí. Tabuľka cookies obsahuje názov, kategóriu, účel a platnosť.
- Google Analytics 4: skript `gtag` sa nesmie načítať pred súhlasom. ID merania je v `window.<SKRATKA>_GA_ID`. Funkcie `startGA`, `stopGA` (pri odvolaní súhlasu vymaže cookies `_ga`) a sledovanie klikov: `rezervacia_klik` (odkazy na rezervačný systém), `telefon_klik` (`tel:`) a `email_klik` (`mailto:`). Texty o Analytics v lište a v OOÚ sa zobrazujú iba vtedy, keď je ID vyplnené.
- Neuvádzaj nič, čo klient nepotvrdil: zálohy, zľavy, recenzie, certifikáty ani „najlepší v meste“. Keď údaj chýba, nechaj v kóde viditeľný komentár `<!-- DOPLNIŤ: ... -->` a vypíš ho na konci v zozname.

## 4. SEO a zdieľanie
- `<title>` v tvare „Hlavná služba Mesto | Názov prevádzky“. Meta description do 160 znakov s mestom a výzvou k akcii. `lang="sk"`, canonical na finálnu doménu.
- Open Graph a Twitter card. Pre `og:image` vytvor samostatný obrázok `og-image.jpg` s rozmermi 1200 × 630 px.
- JSON-LD so správnym typom (`BeautySalon`, `HairSalon`, `Restaurant`, `LocalBusiness`…) a týmito údajmi: name, url, image, telephone, email, address s postalCode, openingHoursSpecification, priceRange a sameAs (IG, FB).
- `robots.txt` a `sitemap.xml` s dnešným dátumom v `lastmod`. Do `<head>` pridaj zástupný riadok pre `google-site-verification`.
- Jedna H1, logická hierarchia H2/H3 a textové odkazy s popisným textom.

## 5. Dizajn
- Štýl a farby podľa dotazníka a loga. Definuj CSS premenné (`--primary`, `--bg`, `--ink`, `--line`, `--accent`…). Kombinuj elegantné serifové písmo na nadpisy s čistým bezpätkovým písmom na text.
- Žiadne generické „AI“ prvky: fialové gradienty, emoji, žiariace efekty, prehnané odznaky ani falošné štatistiky.
- Fotky klienta majú prednosť pred fotobankou. Fotobanku použi iba v hero alebo ako pozadie, a to len vtedy, keď vlastné fotky nestačia.

## 6. Výstup
1. Priečinok `<domena>/` s týmito súbormi: `index.html`, `og-image.jpg`, `robots.txt`, `sitemap.xml`, `img/`, `video/` a `NAHRAT-NA-HOSTING.txt` (postup nasadenia cez Netlify drag-and-drop).
2. Zoznam všetkého, čo chýba alebo treba overiť u klienta (DOPLNIŤ).
3. Kontrolný zoznam pred spustením (časť 7) s výsledkom pri každom bode.
4. Krátky e-mail pre klienta s odkazom na náhľad a otázkami na schválenie.

## 7. Kontrola pred odovzdaním (vykonaj a vypíš výsledok)
- Všetky kotvy v menu a pätičke vedú na existujúce `id`. Všetky obrázky majú `alt`.
- Pred súhlasom sa nenačíta žiadny `googletagmanager` ani `iframe`.
- Telefón (`tel:`), e-mail (`mailto:`) a rezervačné odkazy fungujú.
- Na šírke 375 px nie je vodorovné posúvanie. Skontroluj aj snímky obrazovky na desktope (1440 px) a na mobile.
- Údaje sa zhodujú na všetkých miestach (hero, kontakt, pätička, JSON-LD, OP, OOÚ, rezervačný systém): ceny, hodiny, adresa, IČO, telefón.
- Na stránke nezostal žiadny text „DOPLNIŤ“, „lorem“ ani „TODO“.

## 8. Údaje klienta
[SEM VLOŽ VYPLNENÝ DOTAZNÍK]

Rezervačný systém (odkaz na widget): [URL]
Doména: [doména]
GA4 ID (ak už existuje): [G-XXXXXXXXXX]
Kraj pre inšpektorát SOI: [kraj]
