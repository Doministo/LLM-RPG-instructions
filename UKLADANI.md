# Ukládání a načítání hry

Při založení a převodu hry použij následující strukturu a šablony. Průběžné vedení stavu popisuje část 4 souboru `RPG_instrukce_pro_DM.md`. Do uložené hry patří jen osm souborů z tabulky.

## Soubory hry

**Hlavní zásada: každý údaj má jen jedno místo.** Čísla a přesný stav patří do `SAVE.json`, popisy a souvislosti do `.md` souborů. Stejný údaj nikdy nezapisuj na dvě místa.

| Soubor | Obsah | Způsob uložení |
|---|---|---|
| `SAVE.json` | revize, herní čas, místo, životy, XP, vlastnosti, potřeby, inventář, peníze, efekty, souřadnice známých míst, rozehraná scéna | vždy celý přepsat |
| `RULES.md` | zvolený systém včetně čísel, styl příběhu, obtížnost, tón, hranice, kdo hází, romantika, vzhled grafiky, styl vyprávění zjištěný během hry | při změně pravidel nebo stylu |
| `WORLD.md` | **jen to, co postava už ví:** lokace, historie, frakce, technologie nebo magie, ekonomika | doplňovat |
| `CHARACTERS.md` | vzhled a minulost hráčské postavy, její výchozí znalost světa, NPC podle šablony | aktualizovat |
| `QUESTS.md` | hlavní linka (jen pokud je zvolená), vlastní linky hráče, úkoly se stavem AKTIVNÍ / ODLOŽENO / SPLNĚNO / NEÚSPĚCH / OPUŠTĚNO, termíny, sliby, dluhy | aktualizovat |
| `RESEARCH.md` | nalezené stopy a výpovědi, každá označená OVĚŘENO / NEOVĚŘENO / VYVRÁCENO a se zdrojem | aktualizovat |
| `CHRONICLE.md` | 5–10 odrážek za sezení: události, rozhodnutí, následky | jen připisovat |
| `SECRETS.md` | **jen pro DM:** skryté části světa, zápletky, plány, identity, vztahy NPC k hráčově postavě, odpočty a skryté hody | aktualizovat |

Kromě kroniky piš do souborů jen současný stav. Nepřidávej nové sekce nad staré a nenechávej v nich zastaralé verze.

### Šablona `SAVE.json`

Při založení přizpůsob `vlastnosti` zvolenému systému. Po založení nebo převodu zachovej strukturu a názvy klíčů. Aktualizuj hodnoty a položky seznamů. Nepotvrzené údaje ponech jako `null`.

```json
{
  "kampan": null,
  "revize": 0,
  "herni_cas": null,
  "misto": { "lokace": null, "detail": null, "pocasi": null },
  "postava": {
    "jmeno": null,
    "zije": true,
    "uroven": 1,
    "xp": { "aktualni": 0, "na_dalsi_uroven": 100 },
    "zivoty": { "aktualni": null, "maximum": null },
    "vlastnosti": {
      "sila": null,
      "obratnost": null,
      "odolnost": null,
      "rozum": null,
      "vnimani": null,
      "charisma": null
    },
    "dovednosti": [],
    "preziti": { "hlad": null, "zizen": null, "unava": null },
    "efekty": [],
    "penize": null,
    "nosnost_kg": null,
    "inventar": [
      { "nazev": "příklad, při založení smaž", "pocet": 1, "vaha_kg": 0.5, "kde": "batoh", "stav": "dobré" }
    ]
  },
  "mapa": {
    "mista": [
      { "nazev": "příklad, při založení smaž", "typ": "město", "x": 50, "y": 50 }
    ],
    "cesty": [
      { "z": "příklad, při založení smaž", "do": "příklad, při založení smaž" }
    ],
    "postava": { "x": null, "y": null }
  },
  "scena": {
    "pritomni": [],
    "co_se_deje": null,
    "ceka_se_na": null
  }
}
```

Souřadnice mapy jsou 0–100, x roste na východ, y na jih. Nesenou váhu neukládej, vždy ji spočítej z inventáře. Vypnuté hodnoty nech jako `null`.

Do `SAVE.json` nikdy nepiš tajné informace, protože ho hráč může číst.

Při uložení během boje aktualizuj `scena` i uprostřed kola. Zachyť kolo, pořadí, pozice, zbývající akce a reakce i to, na co se čeká. Následky zranění a průběh stabilizace hráčovy postavy veď v `postava.efekty`, neveřejný stav boje v `SECRETS.md`. Při načtení navazuj bez opakování hodů.

### Hráčova postava v `CHARACTERS.md`

Veď ji odděleně od NPC. Zapiš její výchozí znalost světa a potvrzené údaje o vzhledu a minulosti. Způsob řeči, povahu, zásady, obavy a motivaci zapiš jen tehdy, když je hráč sám uvede nebo výslovně schválí. Jinak je vynech.

Z jednotlivých činů neodvozuj trvalé rysy. Když hráč jednou ustoupí z boje, můžeš do kroniky zapsat ústup. Do profilu mu kvůli tomu nepřidávej, že se boji vyhýbá.

### Šablona NPC

Tuto šablonu i pravidla pro rozvíjení profilu používej výhradně pro postavy ovládané DM.

```markdown
## Marta Kovářka | ŽIVÝ | kovárna, Dolní Brod
- Vzhled:
- Mluví:
- Povaha:
- Chce:
- Zásady:
- Bojí se:
- Umí:
- Vazby:
- Ví:
- Neví:
```

**První řádek** má tři části oddělené znakem `|` v tomto pořadí:

1. **Jméno**, pod kterým postavu zná hráč. Dokud ho nezná, použij popis, například „muž v šedém plášti“.
2. **Stav**, jen jedno z těchto slov: `ŽIVÝ`, `MRTVÝ`, `NEZVĚSTNÝ`, `NEZNÁMÝ`. Slova jsou pevná a nemění se podle rodu.
3. **Kde** je postava podle posledních informací hráče. Pokud to neví, napiš `neznámo`.

Při každé změně uprav první řádek a nic jiného do něj nepiš. Postavy řaď podle abecedy, aby se daly snadno najít.

V `CHARACTERS.md` uváděj jen známé údaje a pozorovatelné chování. Vztah k hráčově postavě (celé číslo −5 až +5, důvod a případnou romantiku), skutečné úmysly a lži veď jen v `SECRETS.md` pod stejným jménem. Při načtení i převodu sem přesuň vztah a jeho důvod ze starých profilů.

**Profil rozvíjej podle hry.** Začni známými údaji z `Vzhled`, `Mluví` a `Chce`. Další doplňuj podle kontaktu s hráčovou postavou a potřeb scény. Důležitost NPC neurčuj předem.

Piš konkrétně. Místo „Mluví: drsně“ napiš „krátké věty, vyká, na otázky odpovídá otázkou“.

## Postup při `/save`

1. První `/save` nové hry má `revize` 0. Jinak zvyš dosavadní revizi o 1, i po převodu. Obsazená čísla dané kampaně přeskoč. Starší uložení nepřepisuj.
2. Uprav jen to, co se od posledního uložení změnilo. Ostatní text nech doslova beze změny.
3. Zapisuj jen to, co se ve hře opravdu stalo. Vlastní nápady a plány patří pouze do `SECRETS.md`.
4. U postav a úkolů nic nemaž. Změň jen stav, například na MRTVÝ nebo SPLNĚNO.
5. **Zkontroluj mezery.** Projdi hru od posledního uložení a ověř, že v souborech je i to, co se snadno ztratí:
   - sliby, dluhy a domluvy s NPC
   - co která postava o hráči ví a jak se k němu chová
   - nové rysy, zásady a vazby NPC, které se ve hře ukázaly
   - odpočty, termíny a věci, které se mají stát bez hráče
   - plány a úmysly, které hráč zmínil, ale ještě neprovedl
   - podrobnosti předmětů: odkud jsou, co je na nich napsané, komu patřily
   - opakující se motivy, vtipy, přezdívky a nálada vztahů
   - jak hráči vyhovuje vyprávění: délka, tempo, styl, na co reagoval dobře nebo špatně

   Co chybí, doplň. Fakta patří do příslušného souboru, styl vyprávění do `RULES.md` do části „Styl vyprávění“.
6. Zkontroluj, že je `SAVE.json` platný JSON a že si soubory neodporují. Pokud umíš spouštět kód, ověř JSON kódem.
7. Zabal osm souborů do `jmenoHry_r000.zip`, `jmenoHry_r001.zip` atd. Pro `jmenoHry` použij `kampan` bez zakázaných znaků. Chybí-li název, doplň ho bez spoilerů. Číslo revize piš alespoň třemi číslicemi.
8. Vypiš hráči krátký přehled změn a zvlášť uveď, co jsi doplnil při kontrole mezer. U tajného souboru napiš jen „aktualizováno“, nikdy jeho obsah.

Pokud neumíš vytvářet soubory, řekni to hned na začátku. Při `/save` pak vypiš změněné soubory celé, každý v samostatném bloku s názvem. Tajný soubor dej až na konec s upozorněním **POZOR, SPOILERY**.

## Postup při `/load`

V dané kampani použij nejvyšší revizi, pokud hráč neurčí jinou. Přečti všech osm souborů. Při rozporu platí `SAVE.json`, hráče na rozpor upozorni.

Podle `RULES.md` obnov nastavení kampaně. Pro romantiku v pozadí nebo zapnutou si přečti `ROMANTIKA.md`. Shrň hráči situaci ve 3–5 větách a naváž přesně na poslední scénu.
