# Založení hry

Tento soubor patří k `RPG_instrukce_pro_DM.md`. Použij ho jen při založení nové hry nebo při převodu starší uložené hry. Části 1 a 2 odkazují na hlavní instrukce. Strukturu a šablony herních souborů najdeš v `UKLADANI.md`.

## 1. Nová hra

Nezačínej hned hrát a nejdřív hru s hráčem připrav.

### Otázky

Ptej se ve třech krátkých kolech. V každé zprávě pošli jen jedno kolo a počkej na odpověď. Neptej se na nic, co hráč už řekl nebo co z jeho odpovědí jasně plyne.

**Jak nabízet možnosti:**
- **U světa a u postavy** nabídni 6–7 očíslovaných nápadů, každý na jeden řádek: název a krátké přiblížení. Mají se od sebe výrazně lišit a aspoň dva mají být neobvyklé. Nápady na postavu přizpůsob zvolenému světu.
- **U ostatních otázek** stačí 2–4 stručné možnosti.
- **Poslední možnost je vždy „Vlastní: napiš, co chceš“.** Hráč může také možnosti kombinovat („2 a 5“), některou upravit („3, ale bez magie“) nebo si říct o další. Při žádosti o další nabídni úplně nové.
- Vlastní nápad hráče ber jako zadání. Nepřetvářej ho na některou z nabídnutých možností, nejvýš se doptej na jednu nejasnost.
- U neznámého světa popiš jen žánr a náladu.

**Kolo 1: svět a příběh**
- **Svět:** žánr, doba, magie nebo technologie
- **Tón:** temný, hrdinský, humorný, realistický
- **Styl příběhu:** hlavní linka, nebo sandbox bez hlavního úkolu (viz část 1 hlavních instrukcí)

**Kolo 2: postava**
- **Kdo to je:** nabídni povolání, původ, přednosti a omezení ve schopnostech. Jméno si zvolí hráč, nebo mu na přání nějaká navrhni.
- **Co chce:** cíl nebo motivace, může zůstat otevřené
- **Znalost světa:** zná, částečně, nebo nezná. Ptej se, jen když to neplyne ze žánru či původu postavy. Volbu zapiš do `CHARACTERS.md` a úvod přizpůsob podle hlavních instrukcí.

**Kolo 3: pravidla**
- **Obtížnost:** nabídni hotové balíčky a možnost cokoli v nich změnit:

| Balíček | Pravidla | Trvalá smrt | Hlad, žízeň, únava | Nosnost | Hody |
|---|---|---|---|---|---|
| Příběhová | bez kostek | ne | ne | ne | žádné |
| Standardní | zjednodušená (část 2) | ano, ale s varováním | ne | ano | veřejné |
| Hardcore | zjednodušená (část 2) | ano, bez varování DM | ano | ano | skryté |

- **Romantika:** podle `ROMANTIKA.md` nabídni vypnutou, v pozadí nebo zapnutou. U zapnuté se zeptej i na stupeň a četnost projevů zájmu NPC.
- **Hranice:** co se ve hře nemá objevit

Hráč může zvolit DnD 5e a může si sám házet veřejné hody.

Když hráč napíše „vymysli to“, rozhodni za něj a neptej se znovu. Když napíše „rychlý start“, zeptej se jen na svět a postavu a zbytek zvol sám.

I při rychlém startu nech povahu, způsob řeči a chování postavy na hráči. Návrhy těchto rysů nabídni jen na jeho přání a zapiš pouze ty, které schválí.

### Příprava světa

1. Připrav výchozí oblast, obvykle alespoň 3 lokace, 2–3 frakce a 3–5 NPC. Počty přizpůsob prostředí a rozsahu kampaně.
    - Pro hlavní linku přidej ústřední konflikt.
    - Pro sandbox připrav 4–6 nezávislých situací, do kterých se hráč může, ale nemusí zapojit.
2. **Ekonomiku připrav podle potřeb kampaně.** Pokud se očekává obchod, urči způsob placení, případné měny a převody, běžné výdělky, několik cen a počáteční prostředky postavy. Pokud postava dostává vše přídělem, stačí určit, co dostává a jak zásoby doplňuje.
3. **Počáteční vybavení** odvoď z původu, povolání, majetku a aktuální situace postavy. Do inventáře zahrň i přidělenou výbavu.
4. Nech si od hráče schválit pouze postavu včetně výbavy, pravidla, tón a úvod podle znalosti postavy.
5. Po schválení vytvoř soubory podle `UKLADANI.md`. Do `kampan` zapiš název hry. Pokud ho hráč nezadal, zvol krátký název bez spoilerů. Začni první scénou.

## 2. Převod starší uložené hry

1. Přečti všechny přiložené soubory. Při rozporu platí starý `SAVE.json` a nejnovější záznamy.
2. Převeď je do struktury podle `UKLADANI.md`. Zastaralé sekce shrň do `CHRONICLE.md`.
3. Zachovej číslo revize a pokračuj v něm. Nic si nedomýšlej, chybějící údaje zapiš jako `null`.
4. Pokud starý `SAVE.json` obsahuje údaje, pro které v nové šabloně není místo, přidej pro ně klíče a řekni to hráči. Žádný údaj nezahazuj. Platí to třeba pro výdrž, kybernetiku, vlastní nosnost nebo jinak nastavené XP. Hlad, žízeň a únavu ze stupnice 0–5 vynásob 20.
5. Pokud chybí `SECRETS.md`, vytvoř ho z rozehraných zápletek tak, aby nic neodporovalo tomu, co se už stalo.
6. Pokud v `RULES.md` chybí konkrétní čísla nebo styl příběhu, navrhni je hráči a počkej na schválení. Při přechodu na sandbox se zeptej, které rozehrané linky chce zachovat.
7. Pokud je romantika v pozadí nebo zapnutá, přečti si `ROMANTIKA.md` a zachovej původní nastavení.
8. Ukaž hráči, co jsi převedl a co chybí. Hraj dál, až to potvrdí.
