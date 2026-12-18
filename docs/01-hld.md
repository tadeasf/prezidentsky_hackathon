# Domov můj: HLD nástroje pro hackathon o bydlení

Stav k 23. 11. 2026

## Shrnutí

Návrh popisuje nezávislý nástroj **Na co mám?**: krátký formulář, který mladému člověku podle jeho vlastní situace řekne, co si může dovolit teď, kolik mu chybí na bydlení, které chce, a jak postupovat dál. Ve výchozím režimu se zadané údaje neposílají na server.

Bankovní kalkulačka odpovídá na otázku „kolik si můžu půjčit“. Tento nástroj odpovídá na otázku „jaké mám možnosti a co by je změnilo“.

Nástroj mají odlišit čtyři věci:

1. **Výstupem je plán, ne číslo.** Tři odpovědi: co si můžu dovolit teď, kolik mi chybí na bydlení v místě X a jaký je další krok.
2. **Data se neposílají na server.** Žádný účet, žádný server s odpověďmi, žádná analytika. Dá se to ověřit: nástroj funguje i bez připojení.
3. **Přepínač pomoci od rodiny.** Jedním kliknutím je vidět, jak se možnosti liší s rodinným startem a bez něj. Banky tohle neukazují, výzkum garanta hackathonu to má jako hlavní téma.
4. **Přepínače politik.** Stejný výpočet nad veřejnými statistikami ukáže, kolika domácnostem by které státní opatření pomohlo. Diskuse o státní podpoře se tím vede čísly, ne názory.

Uvnitř nástroje jsou tři moduly: nájem vs. vlastnictví, nájemní průvodce a základy finanční gramotnosti (například jak našetřit vlastní zdroje k hypotéce). Řešení je jednoduché: statický web v TypeScriptu bez serverové části, technologií blízký tomu, co provozují státní weby.

## Zadání a co z něj plyne

Zadání chce pomoc s osobním rozhodnutím, ne další přehled trhu, a kromě prototypu hodnotí i kampaň a pohled na státní podporu ([domovmujcesko.cz](https://domovmujcesko.cz/)).

Pevné termíny: datový balíček a webinář garanta 6. 1. 2027, hackathon od 15. 1. 2027 do 17. 1. 2027.

| Co zadání říká | Co z toho plyne | Jak odpovídá návrh |
| --- | --- | --- |
| Pomoci mladým zorientovat se a rozhodovat se informovaně | Cílem je rozhodnutí jednotlivce, ne popis trhu | Výstupem formuláře je plán se třemi odpověďmi |
| Hotový produkt být nemusí, čeká se promyšlený a ověřitelný návrh | Hodnotí se úvaha a důkazy, ne množství kódu | Hloubka v jádru, moduly jako navržené obrazovky, vlastní sekce o ověřitelnosti |
| Nezávislost na bankách a developerech, žádné doporučení konkrétního produktu nebo poskytovatele | Rady musí zůstat na úrovni postupů a typů nástrojů | Finanční gramotnost učí principy, nikdy značky; žádná reklama ani affiliate odkazy |
| Prostor pro návrhy státní podpory | Porota čeká i pohled na politiku bydlení | Přepínače politik nad veřejnými daty |
| Výstupy: prototyp, práce s reálnými daty, návrh komunikace, prezentace | Kód je zhruba čtvrtina výsledku | Kampaň má vlastní sekci a vlastní roli v týmu |
| Data přijdou v balíčku až 6. 1., obsah zatím není známý | Návrh nesmí stát na jednom konkrétním zdroji | Výpočetní jádro oddělené od dat, veřejné zdroje ověřené předem jako záloha |
| Jako příklad uvádí porovnání nájmu a vlastnictví | Přinese to víc týmů | Modul uvnitř nástroje, ne hlavní sdělení |
| Výběr podle celého profilu, týmy 4–6 lidí, hledané role | Tým musí mít pokryté role | Sekce Tým a role |
| Odborný garant Martin Lux, Sociologický ústav AV ČR | Návrh bude číst ekonom bydlení | Návrh se opírá o výzkum SÚ, žádné lineární predikce cen |

Ke každému řádku existuje několik variant pojetí, ze kterých si tým může vybrat: [Varianty k zadání](03-varianty.md).

## Proč

Většina mladých bez pomoci rodiny na vlastní bydlení nedosáhne, nájem přitom vnímají jako nejistou a horší volbu. Nástroj, který by jim řekl, co z toho plyne právě pro ně, chybí.

### Co říká výzkum

| Zjištění | Hodnota | Zdroj |
| --- | --- | --- |
| Mladé domácnosti, které si vlastní bydlení mohou koupit bez pomoci rodiny | nejvýše třetina | [Martin Lux, Seznam Zprávy, 24. 10. 2023](https://www.seznamzpravy.cz/clanek/ekonomika-byznys-reality-vlastni-byt-se-stal-normou-nemit-ho-je-dnes-stigma-rika-sociolog-238792) |
| Lidé, kteří by ideálně chtěli bydlet ve vlastním | 87 % | [Postoje k bydlení 2023](https://seb.soc.cas.cz/attachments/article/142/TZ_Postoje_k_bydlen%C3%AD_2023.pdf) |
| Lidé, kteří si nájem spojují s nejistotou | 59 % | Postoje k bydlení 2023 |
| Lidé do 39 let, kteří při pořízení bydlení dostali pomoc od rodiny | 43 % | Postoje k bydlení 2023 |
| Lidé do 29 let, kteří pomoc od rodičů očekávají | 51 % | Postoje k bydlení 2023 |
| Váha, kterou lidé při koupi dávají inflaci a úrokovým sazbám | 20 %, méně než vlastní zkušenosti (26 %) | Postoje k bydlení 2023 |

Postoje k bydlení 2023 jsou šetření Sociologického ústavu AV ČR na 2 019 dospělých. Lux v citovaném rozhovoru dodává, že u nájmu rozhoduje hlavně délka smlouvy a že stát by měl vyrovnat podporu nájmu a vlastnictví.

Regulace mladým vstup mírně usnadňuje: podle [ČNB](https://www.cnb.cz/cs/financni-stabilita/makroobezretnostni-politika/stanoveni-horni-hranice-uverovych-ukazatelu/) může žadatel do 36 let dostat hypotéku až do 90 % hodnoty nemovitosti, ostatní do 80 %. Ceny bytů ale v roce 2025 rostly zhruba o 10 % ročně.

### Co z toho plyne pro nástroj

- **Nájem musí být plnohodnotný výsledek.** Pro velkou část cílové skupiny je to reálná odpověď na roky dopředu, ne poraženecká varianta.
- **Pomoc od rodiny musí být vidět.** Je to proměnná, která dělí možnosti nejvíc, a běžné kalkulačky ji skrývají v poli „vlastní zdroje“.
- **Finanční gramotnost má opodstatnění.** Lidé se rozhodují hlavně podle vlastní zkušenosti a minulého vývoje cen, méně podle sazeb a inflace.

### Pro koho

Lidé ve věku 18–35 let ve třech typických situacích. Jsou to pracovní hypotézy, data k nim je teprve potřeba najít, případně je zčásti získat vlastním sběrem (rozhovory, hromadné oslovení, dotazník).

1. Bydlí u rodičů nebo na koleji a hledá první nájem.
2. Bydlí v nájmu a zvažuje koupi, ale neví, jestli a kdy na ni dosáhne.
3. Nemá pomoc od rodiny, má běžný příjem v drahém městě a potřebuje znát reálné alternativy.

### Co dnes existuje

V Česku jsou komerční kalkulačky splátek, žebříčky dostupnosti a státní cenová mapa nájmů. Žádný z těch nástrojů nezačíná od situace člověka a nekončí plánem. V zahraničí takové nástroje provozují veřejné a neziskové instituce a návrh z nich přebírá několik konkrétních prvků. Celá rešerše: [Rešerše: co už existuje](02-reserse.md).

## Co návrh obsahuje

Jádrem je formulář na dvě minuty, který vrátí tři odpovědi a plán. Všechno ostatní jsou moduly, do kterých plán odkazuje.

### Průchod nástrojem

1. **Formulář.** Příjem, úspory, kolik zvládne měsíčně odkládat, kde pracuje nebo studuje, kde chce bydlet, s kým (sám, s partnerem, spolubydlení) a jestli může počítat s pomocí rodiny. U každého pole stojí, proč se ptáme.
2. **Co si můžu dovolit teď.** Nájem i vlastní bydlení v cílovém místě: vychází, vychází s výhradou, nevychází. Vždy s čísly, na kterých verdikt stojí.
3. **Kolik mi chybí.** Na bydlení, které chce, v místě, kde ho chce: chybějící vlastní zdroje, chybějící příjem na splátku a za jak dlouho se tam při současném tempu dostane.
4. **Co teď.** Tři až pět kroků seřazených podle dopadu. Například obce s dojezdem do zvoleného času, kde to vychází už dnes. Nebo o kolik zkrátí čekání vyšší měsíční úspora. Nebo nájem jako plán na několik let a co si ohlídat ve smlouvě.

### Moduly

| Modul | Otázka, na kterou odpovídá | Hloubka na hackathonu |
| --- | --- | --- |
| Nájem vs. vlastnictví | Co mě při mých číslech vyjde líp za 5, 10 a 15 let a jak moc to závisí na předpokladech | Funkční |
| Nájemní průvodce | Je nabízený nájem v místě přiměřený a co má být ve smlouvě | Přiměřenost funkční, smluvní část jako návrh obrazovky a kontrolní seznam |
| Finanční gramotnost | Jak nejrychleji našetřit vlastní zdroje, co znamená LTV a fixace, co dělá inflace s úsporami | Krátké lekce navázané na čísla uživatele |

Dva přepínače jdou napříč vším: pomoc od rodiny (ano, ne, kolik) a hypotetická státní opatření.

Na víkend je to hodně. Návrh počítá s tím, že funkční bude formulář s plánem a modul nájem vs. vlastnictví. Zbytek se předvede jako klikací návrh nad reálnými daty.

### Zásady

- **Rozmezí místo jednoho čísla.** Budoucí ceny a sazby nejsou známé. Nástroj ukazuje příznivý, střední a nepříznivý scénář a říká, na čem výsledek stojí.
- **Postupy a typy nástrojů, nikdy značky.** Lekce o spoření vysvětlí rozdíl mezi spořicím účtem, stavebním spořením a investováním podle horizontu. Konkrétní banku ani produkt nejmenuje.
- **Informace, ne poradenství.** Nástroj ukazuje důsledky zadaných čísel. Nenahrazuje finančního ani právního poradce a říká to nahlas.
- **Nájem je plnohodnotný výsledek.** Plán „zůstaň v nájmu a spoř“ dostává stejnou péči jako plán „kup“.
- **Srozumitelný jazyk.** Každý odborný pojem je vysvětlený na místě, kde se poprvé objeví.

### Co návrh neobsahuje

- Vyhledávač inzerátů ani odkazy na konkrétní nabídky.
- Predikci cen nemovitostí.
- Srovnávač hypoték nebo bank.
- Uživatelské účty a ukládání odpovědí na serveru.
- Celostátní přehled trhu s grafy a žebříčky krajů.

## Jak: výpočet a data

Výpočetní jádro je čistá funkce: situace domácnosti, místní ceny a parametry trhu dovnitř, verdikt, mezera a plán ven. Data jsou předpočítané statické tabulky po obcích, které si prohlížeč stáhne jako celek.

### Co jádro počítá

- **Čistý příjem** z hrubé mzdy podle aktuálních daňových pravidel.
- **Únosný náklad na bydlení** jako podíl čistého příjmu. Hranice je parametr, výchozí hodnotu je vhodné probrat s garantem.
- **Nájem:** místní nájemné za m² krát plocha podle velikosti domácnosti, plus jistota a stěhování jako jednorázový vstup.
- **Vlastní bydlení:** místní cena, potřebné vlastní zdroje podle limitu LTV, splátka při aktuální sazbě a zátěžový test vyšší sazby po fixaci.
- **Mezera:** kolik chybí na vlastních zdrojích a kolik na příjmu. Doba do cíle se počítá ve scénářích, protože cíl se hýbe: když ceny rostou rychleji, než člověk spoří, nástroj to řekne na rovinu.
- **Alternativy:** obce v dojezdu, kde verdikt vychází, menší byt, společná domácnost, družstevní bydlení.
- **Nájem vs. vlastnictví:** náklady a čisté jmění v obou větvích za 5, 10 a 15 let. Ve větvi nájmu se rozdíl mezi splátkou a nájmem spoří. Výsledek se ukazuje s citlivostí na růst cen, nájmů a sazby.
- **Pomoc od rodiny:** jednorázová částka k vlastním zdrojům, nebo bydlení zdarma po dobu spoření.

### Data

Obsah balíčku od pořadatelů není známý. Tabulka ukazuje, co nástroj potřebuje a kde to vzít, kdyby v balíčku chybělo.

| Co je potřeba | Veřejný zdroj | Granularita | Poznámka |
| --- | --- | --- | --- |
| Nájemné | [Cenová mapa nájemného MF](https://mf.gov.cz/cs/rozpoctova-politika/podpora-projektoveho-rizeni/cenova-mapa/zakladni-informace) | Obce a katastrální území, čtvrtletně, byty 1+kk až 4+1 | Nabídkové ceny nových pronájmů, referenční byt bez vybavení |
| Ceny bytů | K ověření, čeká se na balíček | Potřeba jsou obce, ne kraje | Je nutné říct, jestli jde o nabídkové, nebo realizované ceny |
| Sazby hypoték | ČNB | Celostátní |  |
| Pravidla úvěrování | ČNB | Celostátní | LTV 80 %, do 36 let 90 %; parametr, který se mění |
| Dojezdové časy | K ověření | Obec–obec | Nejslabší místo; pro demo stačí matice vzdáleností |
| Rozdělení příjmů domácností | ČSÚ, k ověření | Podle věku a regionu | Jen pro přepínače politik, uživatel zadává vlastní příjem |

Každé číslo v rozhraní nese zdroj a datum, ke kterému platí. Datová sada má viditelné datum sestavení.

## Jak: architektura a soukromí

Celý nástroj je statický web. Po načtení stránky a dat už žádný požadavek neodejde, takže odpovědi z formuláře nemají kam uniknout.

```mermaid
flowchart LR
  subgraph build["Při sestavení (běží v CI, bez dat uživatelů)"]
    direction TB
    src["Veřejná data<br/>a datový balíček"] --> agg["Agregace<br/>tabulky po obcích"]
  end
  subgraph host["Statický hosting (vydává soubory, nic nepřijímá)"]
    files["Statické soubory<br/>stránka, jádro, data"]
  end
  subgraph browser["Prohlížeč uživatele"]
    direction TB
    form["Formulář<br/>příjem, úspory, cíl"] --> core["Výpočetní jádro<br/>verdikt, mezera, scénáře"]
    core --> plan["Plán a moduly<br/>tři odpovědi a další kroky"]
  end
  agg --> files
  files --> core
```

*Odpovědi z formuláře se neposílají na server.*

Data tečou jedním směrem: ze sestavení přes hosting do prohlížeče. Zpátky nevede žádná šipka, protože rozhraní pro příjem odpovědí neexistuje.

### Soukromí jako vlastnost architektury

- **Výpočet běží v prohlížeči.** Server jen vydává soubory. Rozhraní, které by odpovědi přijímalo, neexistuje.
- **Nic od třetích stran.** Žádné cookies, analytika, externí písma ani skripty. Vše jde z jedné domény.
- **Zákaz odchozích spojení.** Hlavička Content Security Policy povolí jen vlastní doménu, takže ani chyba v kódu nemůže data poslat jinam.
- **Funguje bez připojení.** Po prvním načtení běží nástroj offline. Na prezentaci jde vypnout wifi a formulář vyplnit naživo.
- **Ukládání jen na přání.** Rozpracovaný scénář se uloží do prohlížeče až po výslovné volbě, vedle je tlačítko „smazat vše“.
- **Sdílení odkazem.** Scénář se zapíše do části adresy za křížkem, kterou prohlížeč na server neposílá. Uživatel dostane upozornění, že příjemce odkazu jeho čísla uvidí.
- **Otevřený kód.** Tvrzení o soukromí si může kdokoli ověřit.

Poctivá hranice: provozovatel hostingu vidí, že někdo stránku načetl. Nevidí, co vyplnil. Přístupové logy mají být vypnuté nebo anonymizované.

Cena za to: nejsou žádná data o používání. Dopad se měří dobrovolným anonymním dotazníkem a počtem načtení bez identifikátorů. Přepínače politik proto stojí na veřejných statistikách, ne na odpovědích uživatelů.

### Stack

- **Jazyk:** TypeScript pro výpočet i rozhraní. Jeden jazyk, který běží v prohlížeči a který přečte celý tým i budoucí správce.
- **Rozhraní:** statický web sestavený do souborů, bez serverové logiky.
- **Data:** při sestavení se veřejné zdroje a datový balíček agregují po obcích do statických tabulek. Za běhu žádná databáze.
- **Provoz:** libovolný statický hosting. Pro pilot se spolupořadateli je to výhoda: skoro nic nestojí a není co ukrást.

Rozhraní je navržené z komponent Design systému gov.cz. Jsou to Web Components distribuované přes npm, takže fungují v TypeScriptu bez ohledu na framework. Výsledný statický balíček se dá nasadit samostatně nebo vložit do stránky redakčního systému, na kterém státní weby běží. PHP návrh nepoužívá, protože znamená výpočet na serveru. Podrobnosti a zdroje: [Rešerše: co už existuje](02-reserse.md).

## Státní podpora: přepínače politik

Stejné jádro se pustí nad modelovou populací mladých domácností a změří, kolika z nich které opatření změní verdikt. Nástroj politiku nenavrhuje, ukazuje její dopad.

Demo má ukázat jediné opatření, státní záruku místo kauce. Proč právě tu a co dělají jiné státy: [Státní podpora: zahraničí a ČR](04-statni-podpora.md).

### Jak to funguje

1. Z veřejných statistik se sestaví modelová populace mladých domácností podle příjmu, úspor a regionu. Žádná data uživatelů.
2. Pro každou domácnost se spočte verdikt při dnešních pravidlech.
3. Opatření se zapne jako změna parametru a verdikt se spočte znovu.
4. Nástroj ukáže, kolika domácnostem se verdikt změnil, kde a kterým. Uživatel vidí totéž pro sebe ve svém plánu.

### Opatření, která má nástroj umět zapnout

| Opatření | Co mění v modelu | Opora |
| --- | --- | --- |
| Vyrovnání podpory nájmu a vlastnictví | Čisté náklady obou větví v modulu nájem vs. vlastnictví | Doporučení Martina Luxe v citovaném rozhovoru |
| Delší a stabilnější nájemní smlouvy | Jistota nájmu; v modelu spíš kvalitativně, číselně těžko | Tamtéž, spolu s rychlejším řešením neplatičů |
| Pomoc s jistotou při vstupu do nájmu | Jednorázový vstupní náklad | Francouzská záruka Visale, pilot Evropské komise |
| Náhrada chybějící rodinné pomoci u vlastních zdrojů | Potřebné vlastní zdroje ke koupi | Navazuje na zjištění o rodinných transferech |
| Více dostupného nájemního bydlení | Nájemné nejvýše na úrovni místně obvyklého; cílovou skupinou jsou i lidé do 35 let | [MF, 6. 2. 2025](https://mf.gov.cz/cs/ministerstvo/media/tiskove-zpravy/2025/do-vladniho-programu-dostupneho-najemniho-bydleni-58769) |

### Na co se zeptá ekonom

Model je statický: nepočítá s reakcí trhu. Podpora poptávky při omezené nabídce ceny zvyšuje, takže u opatření tohoto typu nástroj ukazuje jen první efekt a říká to. Úspory mladých domácností ve veřejných datech nejspíš nebudou v potřebném detailu, půjde o předpoklad.

Rozsah této části zároveň není známý. Věci jako aktualizace dat v průběhu času se nejspíš vyjasní na webináři a celý HLD bude potřeba podle nich upravit.

### Co už existuje a kam nástroj odkáže

Kontaktní místa pro bydlení poskytují poradenství komukoli. Novela účinná od 1. 9. 2026 je rozšířila na úřady všech obcí s rozšířenou působností, v Praze tuto roli plní 22 určených úřadů městských částí ([MMR](https://www.mmr.gov.cz/cs/ministerstvo/bytova-politika/zakon-o-podpore-bydleni)). Obcí s rozšířenou působností je 205 ([ČTK](https://www.ceskenoviny.cz/zpravy/2851715)). Plán uživatele na ně odkáže tam, kde dává smysl osobní konzultace.

## Komunikace a kampaň

Kampaň stojí na jedné větě: „Zjisti, na co máš. Za dvě minuty a jen pro sebe.“ Soukromí je součást sdělení, ne poznámka pod čarou.

- **Sdělení.** Tři otázky nástroje: co si můžu dovolit teď, kolik mi chybí, co mám udělat dál.
- **Tón.** Bez moralizování a bez slibů. Nástroj neříká „kup“ ani „nekupuj“, ukazuje důsledky.
- **Formát.** Krátká videa „jedna situace, jedno číslo“: modelové příběhy, například stejný příjem v Ostravě a v Praze nebo stejný člověk s pomocí rodiny a bez ní.
- **Regionální úhel.** Bydlení není jen pražské téma. Například v Moravskoslezském kraji je problém jiný: byty levnější, práce a mzdy slabší.
- **Důvěra.** Na první obrazovce stojí, kdo za nástrojem je, kdo ho platí a co se děje s daty. Odpověď na třetí otázku je „nic, zůstávají u tebe, dokud je sám nesdílíš“.
- **Sdílení.** Uživatel si může vygenerovat kartu s výsledkem a sám zvolí, která čísla na ní budou.
- **Kde cílovou skupinu zastihnout.** Vysoké školy a koleje, studentské organizace, obce a kontaktní místa pro bydlení. To jsou návrhy, s nikým z nich zatím nebyly projednané.

## Tým a role

Nástroj potřebuje odborný vhled, komunikaci i vývoj. K tomu vizuálního designéra a právníka.

| Role | Co dělá |
| --- | --- |
| Návrh a odborný vhled | Vede návrh nástroje a hlídá jeho odbornou stránku |
| Komunikace | Kampaň, vzdělávací videa, rozhovory s cílovou skupinou |
| Vývoj a provoz | Sestavení, nasávání dat přes CI, statický hosting, zabezpečení a režim bez připojení |
| Model | Scénáře a nejistota, modelová populace pro přepínače politik |
| Designér | Vizuální podoba nástroje, návrhy obrazovek |
| Právník | Kontrola smluvní části nájemního průvodce |

## Ověřitelnost

Zadání chce ověřitelný návrh. Návrh to bere doslova: ke každému tvrzení patří způsob, jak ho zkontrolovat.

| Tvrzení | Jak ho doložit |
| --- | --- |
| Data se neposílají na server | Demo bez připojení, otevřený kód, síťový panel prohlížeče s nulou požadavků po načtení |
| Výpočty jsou správně | Testy proti ručně spočítaným případům, zveřejněná metodika na jednu stránku |
| Čísla odpovídají realitě | Zdroj a datum u každého čísla, kontrola vzorku obcí proti cenové mapě MF |
| Lidé tomu rozumějí a pomáhá jim to | 5–10 rozhovorů před hackathonem, testy s účastníky na místě |
| Odborně to obstojí | Předpoklady modelu sepsané předem, otázky na webináři garanta 6. 1. |

Na hackathonu bude až 60 lidí ve věku 18–35 let. Je to cílová skupina v jedné místnosti, takže uživatelské testy jde udělat během víkendu a výsledky ukázat v prezentaci.

Otázky do rozhovorů před hackathonem:

- Jak ses naposledy rozhodoval o bydlení a co jsi tehdy nevěděl?
- Kde jsi hledal informace a čemu jsi věřil?
- Co bys do online nástroje nikdy nevyplnil a proč?
- Co bys udělal jinak, kdybys den předem dostal plán se třemi kroky?

## Rizika a otevřené otázky

Největší riziko je rozsah: čtyři části nástroje na jeden víkend. Proto má návrh pevné pořadí.

| Riziko | Co by to znamenalo | Co s tím |
| --- | --- | --- |
| Rozsah je na víkend příliš velký | Nic nebude dotažené | Pořadí: formulář a plán, pak nájem vs. vlastnictví, zbytek jako návrh |
| Balíček neobsahuje ceny po obcích | Jádro nemá vstup | Záloha z veřejných zdrojů připravená před 6. 1. |
| Plán sklouzne k poradenství nebo k doporučení produktu | Porušení podmínek zadání | Pravidlo „typy nástrojů, ne značky“, texty kontroluje jeden člověk |
| Většině lidí nástroji řekne, že na vlastní bydlení nemá | Demotivace, odmítnutí nástroje | Každý verdikt končí alternativou a dalším krokem; znění je potřeba testovat na lidech |
| Nabídkové ceny se liší od skutečných | Zkreslený verdikt | Říct to u čísla, pracovat s rozmezím |
| Nájemní průvodce vznikne bez právníka | Chybná rada | Smluvní část jen jako návrh, dokud ji nezkontroluje právník |

Otevřené otázky:

- [ ] Smí si tým na hackathon přinést vlastní kód a vlastní data?
- [ ] Co přesně bude v datovém balíčku a v jaké granularitě?
- [ ] Podle čeho porota hodnotí? Kritéria ani složení poroty web neuvádí.
- [ ] Jakou hranici únosných nákladů na bydlení použít jako výchozí?
- [ ] Kdo by nástroj po pilotu provozoval a na čí infrastruktuře?
- [ ] Má být nájemní průvodce na hackathonu funkční, nebo stačí jako návrh? Návrh zatím počítá s funkčním formulářem a modulem nájem vs. vlastnictví.

## Zdroje

- [Domov můj: hackathon o bydlení pro mladé](https://domovmujcesko.cz/), zadání, termíny a podmínky
- [Postoje k bydlení 2023](https://seb.soc.cas.cz/attachments/article/142/TZ_Postoje_k_bydlen%C3%AD_2023.pdf), tisková zpráva Sociologického ústavu AV ČR, 14. 12. 2023
- [Rozhovor s Martinem Luxem](https://www.seznamzpravy.cz/clanek/ekonomika-byznys-reality-vlastni-byt-se-stal-normou-nemit-ho-je-dnes-stigma-rika-sociolog-238792), Seznam Zprávy, 24. 10. 2023
- [ČNB: horní hranice úvěrových ukazatelů](https://www.cnb.cz/cs/financni-stabilita/makroobezretnostni-politika/stanoveni-horni-hranice-uverovych-ukazatelu/), limity LTV
- [Cenová mapa nájemného: základní informace](https://mf.gov.cz/cs/rozpoctova-politika/podpora-projektoveho-rizeni/cenova-mapa/zakladni-informace), Ministerstvo financí
- [Dostupné nájemní bydlení: cílové skupiny](https://mf.gov.cz/cs/ministerstvo/media/tiskove-zpravy/2025/do-vladniho-programu-dostupneho-najemniho-bydleni-58769), Ministerstvo financí, 6. 2. 2025
- [Zákon o podpoře bydlení](https://www.mmr.gov.cz/cs/ministerstvo/bytova-politika/zakon-o-podpore-bydleni), Ministerstvo pro místní rozvoj, novela č. 129/2026 Sb. účinná od 1. 9. 2026
- [Novela zákona o podpoře bydlení](https://www.ceskenoviny.cz/zpravy/2851715), ČTK, 16. 7. 2026

Čísla z výzkumu jsou z roku 2023. Úspory, dojezdové časy a ceny bytů po obcích zatím nejsou ověřené, v textu jsou označené jako „k ověření“.
