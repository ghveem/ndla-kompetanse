# CLAUDE.md for ndla-kompetanse (grep-oversikt)

Statisk nettside på GitHub Pages som viser status på kompetansemål (KM), kompetansemålsett (KV), kjerneelement (KE), læreplanar og fagkodar frå Udir sitt Grep-register, avgrensa til faga NDLA dekker. Live: https://ghveem.github.io/ndla-kompetanse/. Sjå README.md for funksjonar og API-funn.

## Formål og avgrensingar

- Mål: gi redaktørar oversikt over Grep-kodar i faga NDLA dekker, og varsle når kodar går ut eller blir erstatta, så artiklar kan merkast rett
- Berre faga i `data/ndla-fagnavn.json` er med
- Verktøyet les berre frå Udir og search-api. Det endrar ikkje artiklar eller merking i NDLA, det gjer redaktørane i ED

## Køyring

- Krev Node 18+ (innebygd `fetch`), ingen `npm install`
- `node scripts/fetch-grep-data.mjs` hentar Grep-data og skriv `data/grep-snapshot.json`, `changelog.json`, `erstatninger.json` og `siste-kjoring-endringar.json`
- `node scripts/fetch-artikkel-merking.mjs` skriv `data/artikkel-merking.json`. Må køyrast etter det fyrste, sidan det les `grep-snapshot.json`
- `node scripts/send-slack-varsel.mjs` les `data/siste-kjoring-endringar.json` og postar til `SLACK_WEBHOOK_URL` (berre som GitHub-secret). Utan variabelen hoppar det stille over
- `.github/workflows/update-grep-data.yml` køyrer måndagar kl. 04:15 UTC, ved kvar push til `main` og manuelt, committar data som «Oppdater Grep-data [automatisk]» og deployar (Node 20 i workflowen)

## Struktur

- `index.html`: heile appen (oppslag, søk, endringslogg, artikkel-sjekk, fagoversikt, om). Fanene har eigne URL-ar (`#sok`, `#fag`, `#endringar`, `#artikkel`, `#om`)
- `scripts/`: dei tre skripta over
- `data/ndla-fagnavn.json` styrer kva NDLA-fag som blir henta. `data/ndla-laereplan-manuell.json` har manuelle rettingar når matchinga bommar
- Resten av `data/` er generert. Ikkje rediger for hand, med unntak av å fjerne falske hendingar etter feila oppslag (sjå `bd33efa`)

## Fallgruver

- Search-api brukar `grep-codes` (kebab-case), ikkje `grepCodes`. Feltet `grepCodes` i svaret er alltid tomt
- KV-kodar gir 0 treff i artikkel-sjekken, fordi artiklar berre blir merka med KM og KE
- Grep-URL-ar: `https://data.udir.no/kl06/v201906/{type-plural}` og `.../{kode}`. Versjonen kan overstyrast med miljøvariabelen `GREP_VERSJON`
- Eit feila detaljoppslag for ein ny kode får den gamle koden til å miste `erstattesAv`, og kompetansemål mistar koplinga til kompetansemålsettet. Difor prøver `fetchJson` opptil 6 gonger ved nettverksfeil og 5xx/429 (lengre venting ved 429), og feilar eitt detaljoppslag likevel, avbryt skriptet utan å skrive data. Ei erstatning som forsvinn blir berre logga som åtvaring
- Udir strupar ved for mange førespurnader. `GREP_CONCURRENCY` er 2 som standard, ikkje auk han utan grunn. Artikkel-skriptet mot search-api brukar `ARTIKKEL_CONCURRENCY` (standard 8)
- `index.html` har innebygde reservedata (`FALLBACK_SNAPSHOT`, `FALLBACK_CHANGELOG`, `FALLBACK_ARTIKLAR`, `FALLBACK_ERSTATNINGER`) som blir viste viss ei `data/*.json`-fil ikkje kan lastast. Dei er eksempel, ikkje ekte data, og bør ikkje forvekslast med `data/`
- `location.hash` er reservert til fane-routing i `index.html`. Bruk `scrollIntoView` og ikkje ankerlenker inne i appen
- Dei automatiske data-commitane gjer at historikken er full av støy. Bruk `git log --invert-grep --grep=automatisk`
- Pull før du pushar, sidan workflowen committar til `main`

## Reglar

- Bruk git med små, tydelege commits, og aldri push direkte til `main`. Bruk eiga grein og PR
- Trygg .gitignore, ingen hemmelegheiter eller tokens i repoet
- Sikkerheit: sjå gjennom `git diff --cached` etter nøklar, tokens og passord før kvar commit. Ikkje lim hemmelegheiter inn i commit-meldingar, PR-ar eller issues
- `SLACK_WEBHOOK_URL` skal berre liggje som GitHub-secret. Ikkje skriv han ut i logg, data eller dokumentasjon (berre `...` som plassholdar). Repoet er offentleg, og `.gitignore` dekkjer `.env*`, `*.pem` og `*.key`
- Data frå Udir og search-api (titlar, kodar, URL-ar) blir sett inn i `index.html` med `innerHTML`. All slik data skal gjennom `esc()` (òg i `href` og `data-*`). Bruk aldri `eval` eller `document.write`
- Eksterne lenker skal ha `target="_blank"` saman med `rel="noopener"`. Dei dynamiske lenkene frå data går gjennom `esc()`, men verdien blir ikkje sjekka for skjema. Ikkje bygg `href` av data frå Udir eller search-api utan at han startar med `https://`
- `update-grep-data.yml` har `contents: write` (botten committar data rett til `main`, det er det einaste unntaket frå grein-og-PR-regelen), `pages: write` og `id-token: write`. Actions er pinna med tag (`@v3` til `@v5`), ikkje commit-SHA. Ikkje bruk `pull_request_target`. Hald `permissions` minimale (standardrettar for workflows i repoet er `read`, og `main` har ikkje grein-vern, sjekka 2026-12-14)
- Repoet er offentleg. Secret scanning og push protection er av i GitHub (sjekka 2026-12-14). Eigaren bør skru dei på (Settings, Code security). Ikkje endre GitHub-innstillingar frå Claude
- Pages-kjelda er «GitHub Actions» (`build_type: workflow`), så deploy går berre via `update-grep-data.yml`
- Prosjektet har ingen avhengigheiter og ingen `package-lock.json`, så `npm audit` gjeld ikkje. Dependabot security updates er på i GitHub
- Oppdater README.md når noko endrar seg
- Bruk /ndla-brand for UI
- Skriv nynorsk, utan tankestrek, bruk «me» og «K.I.»
- Gjer berre det som er bede om, kvar endra linje skal følgje av oppgåva
