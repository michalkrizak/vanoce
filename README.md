# Web „New York 2027“ 🗽

Statický web pro Karolínu: zlatý trezor (tajná čísla 1, 0, 0, 8 z krabiček odjistí vnější zámky, číslo letu **643** z palubenky otevře jádro; pak animace letu Praha → New York), odpočet do odletu, plán po dnech s interaktivní mapou, fotky míst, bydlení, bucket list a užitečné info.

## Soubory
- `index.html`: celý web (HTML, CSS i JS v jednom souboru)
- `img/`: fotky míst z Wikimedia Commons

## Jak web zveřejnit (zdarma)
**GitLab Pages (osobní účet):**
1. Na gitlab.com založ prázdný projekt (bez README), třeba `ny2027`. Viditelnost může být **Private**.
2. V této složce: `git remote add origin https://gitlab.com/<uzivatel>/ny2027.git` a `git push -u origin main`.
3. Soubor `.gitlab-ci.yml` web sám nasadí. Průběh je v **Build → Pipelines**, adresa v **Deploy → Pages**.
4. U soukromého projektu nastav v **Settings → General → Visibility → Pages** volbu **Everyone**, jinak by web vyžadoval přihlášení.
5. Nový účet může před prvním spuštěním pipeline chtít ověření (telefon nebo karta).

**Netlify Drop (záloha):**
1. Otevři https://app.netlify.com/drop.
2. Přetáhni tam **celou složku `web`**.
3. Za pár vteřin dostaneš adresu `něco.netlify.app`, kterou si v nastavení můžeš přejmenovat (Site settings → Change site name).

Funguje i GitHub Pages, Cloudflare Pages nebo Vercel.

Mapa potřebuje web běžící přes http(s). Otevřená lokálně jako `file://` se načíst nemusí.

## Úpravy
- **Plán po dnech:** pole `DAYS` v `index.html`. Každý den má zastávky s časem, názvem, popisem, fotkou (`img/…`) a souřadnicemi.
- **Bucket list:** pole `LISTS`.
- **Galerie:** pole `GALLERY`.
- **Trezor:** konstanty `DIGITS`, `FINAL` a texty `HINTS`.

Postup v trezoru i odemčení si prohlížeč pamatuje. Pro nový test otevři adresu s `?reset` na konci (nebo ↺ vpravo dole na trezoru).

## Poznámky
- Heslo je jen herní. Na web nedávej nic citlivého (kód ke dveřím, rezervační kódy, čísla pasů).
- Stránka má `noindex`, takže ji vyhledávače nebudou zobrazovat.
- Volba ubytování se ukládá jen v prohlížeči (`ny-stay`), na web se nikam neodesílá. Ceny ani rezervační kódy na webu nejsou.
