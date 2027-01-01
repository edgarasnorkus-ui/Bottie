# Bottie: Burtininko režimas (vaiko versija)

## Vad du får ändra
- `burtai.js`: barnets startsida, meny (`MG_NAV`), dolda sidor (`MG_HIDE`) och inställningskortet.
- `burtai.jpg`: bilden i spelportalen. `MG_ART` i `burtai.js` är långa SVG-strängar: sök med grep, läs inte raderna i sin helhet. `burtai.css` slutar med ett inbäddat typsnitt som inte behöver läsas.
- `burtai.css`: trollkarlstemat. Allt ska ligga under `.mg`, `.mg-*` eller `html[data-magic]`, så att andra enheter inte påverkas.

Ändra **inte** `index.html`, `sw.js` eller andra filer. `index.html` är över 1 MB: läs aldrig hela filen, sök med grep om du måste slå upp något. Om en ändring kräver `index.html`, berätta det för användaren och vänta.

## Hur det hänger ihop
`index.html` laddar `burtai.css` och `burtai.js`. Läget slås på per enhet (`localStorage['bottie-magic']` = barnets namn, läses med `magicKid()`). Då anropar appen `renderHomeM()` i stället för den vanliga startsidan, och `mgFill()` när inställningarna öppnas. Behåll de namnen.

`sw.js` hämtar filerna från nätet först, så ändringar syns utan versionsbyte (GitHub Pages kan dröja upp till tio minuter).

## Funktioner i appen som får användas
- DOM: `$(id)`, `haMk(tag,klass,text)`, `setView(namn)`
- Data: `notes` (synkad lista), `touch(post)` och sedan `save()` efter ändring
- Egna uppgifter: poster med `kind:'mytodo'`, fälten `id, child, text, done, doneAt, created, updated, deleted`
- Kalender: `dayList(datum)`, `dkey(datum)`
- Sparpengar: `walItem(barn,false)`, `walBal(post)`, `kr(belopp)`, `WAL.kid`
- Poäng: `weekPtsOf(barn,0)`, `choreCfg().goal`, `chProf`
- Skola och väder: `schoolRaw()`, `WX`, `deg()`, `wiKind()`, `wiSvg()` (ger ett element, inte text)
- Övrigt: `kidsList()`

## Regler
- Svara användaren på svenska. All text i appen är på litauiska.
- Visa en skiss innan du bygger ny design, och ändra bara det som efterfrågas.
- Inga emoji-ikoner, inga versala etiketter. Lugna och mjuka animationer, och respektera `prefers-reduced-motion`.
- Eget trollkarlstema: inga figurer, namn, loggor eller vapen från Harry Potter eller andra verk.
- Repot är **publikt**: inga nycklar, tokens, adresser till Apps Script eller webhooks, och inga personuppgifter i koden.
- Syntaxkolla med `node --check burtai.js`, och testa på telefonbredd (393 px) och iPad liggande (1180 px).
