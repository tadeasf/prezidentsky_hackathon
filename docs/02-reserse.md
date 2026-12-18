# Rešerše: co už existuje

## Omezení rešerše

- **Průchod nástroji byl jen čtením stránek.** U devatenácti nástrojů se procházely jejich veřejné stránky: pole, výstupy, výzvy k akci a požadované údaje. Modelová čísla se nikde nevyplňovala, protože prohlížeč nebyl dostupný. E2E test nástrojů zatím neproběhl.
- **Tři bankovní formuláře se nenačetly.** U České spořitelny, Raiffeisenbank a Komerční banky je popsané jen to, co stránka slibuje.
- **Chybějící český nástroj.** Závěr, že v Česku není nezávislý nástroj, který by vyšel ze situace člověka a skončil plánem, znamená, že ho rešerše nenašla.
- **Technologie státních webů.** Co běží na hrad.cz a kde jsou státní weby hostované, se nepodařilo zjistit.
- **Přístupnost.** Přesné požadavky zákona o přístupnosti zatím nejsou ověřené.

## Závěr

V Česku existují kalkulačky splátek, žebříčky dostupnosti a státní cenová mapa nájmů. Nezávislý nástroj, který by vyšel ze situace člověka a skončil plánem, rešerše nenašla. V zahraničí takové nástroje provozují veřejné nebo neziskové instituce a je z nich co převzít.

Rešerše prošla devatenáct nástrojů stránku po stránce, včetně šesti bank. E2E test zatím neproběhl.

| Co převzít | Odkud | Kam to v nástroji patří |
| --- | --- | --- |
| Veřejně zveřejněný popis algoritmu a jeho vlastníka | MoneyHelper, Británie | Důvěra a ověřitelnost |
| Zátěžový test: co se stane se splátkou při vyšší sazbě | MoneyHelper, Británie | Verdikt u vlastního bydlení |
| Posuvník u každého předpokladu, výsledek se mění hned | Kalkulačka New York Times | Modul nájem vs. vlastnictví |
| Dostupnost počítaná jako bydlení plus doprava | H+T Index, USA | Alternativy v dojezdu |
| Kontrola konkrétního nájmu proti oficiální referenci a navazující poradna zdarma | Paříž, Berlín, Vídeň | Nájemní průvodce, reference je cenová mapa MF |
| Průvodce prvním bydlením psaný pro mladé nezávislou institucí | Nibud a Wijzer in geldzaken, Nizozemsko | Finanční gramotnost a tón |
| Hotové komponenty a vzhled státní služby | Design systém gov.cz | Rozhraní, přístupnost, převzetí státem |

Antivzor, vůči kterému se návrh vymezuje: kalkulačky, které výsledek vydají až za jméno, e-mail a telefon.

## České nástroje

Česká nabídka se dělí na tři skupiny: komerční kalkulačky, popisy trhu a příručky pro nájemníky. Žádná z nich nespojuje osobní situaci, místní ceny a další krok.

| Nástroj | Kdo za ním stojí | Co dělá | Co z toho pro návrh |
| --- | --- | --- | --- |
| [Cenová mapa nájemného](https://mf.gov.cz/cenova-mapa-najemneho) | Ministerstvo financí | Odhad nájemného po obcích a katastrálních územích, čtyřikrát ročně, tabulka a dvě interaktivní mapy, medián i krajní hodnoty | Jsou to data, ne rada. Zdroj pro přiměřenost nájmu |
| [Hypotéka vs. nájem](https://www.kurzy.cz/hypoteky/hypoteka-najem-sporeni/) | Kurzy.cz | Porovná úspory v nájmu a s hypotékou z desítek parametrů | Uživatel musí všechny vstupy znát. Navržený nástroj je předvyplní z místních dat |
| [Kalkulačka příspěvku na bydlení](https://www.banky.cz/clanky/kalkulacka-prispevku-na-bydleni/) | Banky.cz, obdobně E15 | Orientační výše dávky podle domácnosti, místa a nákladů | Vzor krátkého formuláře. Plán může na možný nárok upozornit |
| [Dojezd vs. cena nemovitosti](https://www.estav.cz/cz/9425) | Kalkulačka Matěje Macháče, popsaná na ESTAV.cz | Vyčíslí finanční náročnost dojezdu proti ceně nemovitosti v dané lokalitě | Stejná myšlenka jako alternativy v dojezdu v tomto návrhu. Nezahrnuje růst cen |
| [Mapa dostupnosti bydlení podle okresů](https://www.seznamzpravy.cz/clanek/ekonomika-byznys-reality-mapa-kde-jsou-byty-jeste-na-dosah-teplice-jsou-nejvyhodnejsi-199827) | Seznam Zprávy | Ukáže, jak je na tom který okres | Popis trhu, ne osobní rozhodnutí |
| [Odhad ceny bytu online](https://www.mesec.cz/kalkulacky/odhad-ceny-nemovitosti) | Měšec.cz | Odhad ceny po zadání jména, e-mailu a telefonu | Antivzor: výsledek výměnou za kontakt |
| [Nájem bytu v otázkách a odpovědích](https://iure.org/d/sites/default/files/article/downloads/najem_bytu_v_otazkach_a_odpovedich_1.pdf) | Iuridicum Remedium | Příručka: jak má vypadat nájemní smlouva, příběhy, vzory podání | Obsahový základ nájemního průvodce a možný partner pro právní kontrolu |
| [Iniciativa nájemníků a nájemnic](https://www.goethe.de/prj/jad/cs/the/hou/25290569.html) | Komunitní iniciativa, od roku 2022 | Setkání nájemníků a praktická příručka o nájemním bydlení | Hlas cílové skupiny, možný partner pro testování |
| [Kontaktní místa pro bydlení](https://www.mmr.gov.cz/cs/ministerstvo/bytova-politika/zakon-o-podpore-bydleni) | Od 1. 9. 2026 všechny obce s rozšířenou působností, v Praze 22 určených městských částí | Osobní poradenství v bydlení | Místo, kam plán odkáže na konzultaci |

Ministerstvo financí u cenové mapy výslovně uvádí, že popisuje nabídkové ceny a nemá sloužit k nastavování nájemného ([otázky a odpovědi MF](https://mf.gov.cz/cs/rozpoctova-politika/podpora-projektoveho-rizeni/cenova-mapa/faq-k-cenovym-mapam)). V nájemním průvodci má proto sloužit jako orientace, ne jako verdikt.

## Zahraniční nástroje

Nejblíž záměru návrhu jsou nástroje, které provozuje veřejná nebo nezisková instituce a které nic neprodávají. Dělí se na tři druhy: co si můžu dovolit, je můj nájem v pořádku a kde se dá žít levněji.

| Nástroj | Země a provozovatel | Co dělá | Co si vzít |
| --- | --- | --- | --- |
| [Mortgage affordability calculator](https://www.gov.uk/algorithmic-transparency-records/money-and-pensions-service-mortgage-affordability-calculator) | Británie, Money and Pensions Service (MoneyHelper) | Odhadne, kolik si člověk může půjčit a jakou část příjmu spolknou splátky a nezbytné výdaje | Záznam v registru algoritmické transparentnosti: účel, vlastník, logika výpočtu |
| [Rent vs. Buy](https://dc.urbanturf.com/articles/blog/the_new_and_improved_rent_v._buy_calculator/8520) | USA, New York Times | Počítá náklady koupě a nájmu rok po roce a ukazuje bod zvratu | Posuvníky u předpokladů s okamžitou změnou výsledku |
| [H+T Affordability Index](https://cnt.org/node/37) | USA, Center for Neighborhood Technology | Mapa nákladů na bydlení a dopravu po čtvrtích | Dostupnost jako součet bydlení a dopravy, hranice 45 % příjmu místo 30 % jen za bydlení |
| [Test my rent](https://www.service-public.gouv.fr/particuliers/vosdroits/R56280?lang=en) | Francie, portál veřejné správy; Paříž, obdobně Lyon | Ověří, jestli nájem odpovídá místním pravidlům | Jednoduchý simulátor na státním portálu |
| [Mietpreisprüfstelle](https://www.berlin.de/en/news/9514648-5559700-mietpreispruefstelle-geht-an-den-start.en.html) | Německo, město Berlín | Bezplatná kontrola výše nájmu, předem online orientace | Online kontrola navázaná na lidskou poradnu |
| [Kalkulačka zvýšení nájmu](https://www.vol.at/rent-increase-in-vienna-new-calculator-checks-the-costs/10616621) | Rakousko, město Vídeň | Ověří, jestli oznámené zvýšení nájmu odpovídá pravidlům; při nesrovnalosti odkáže na bezplatnou městskou poradnu | Nástroj pro jednu konkrétní životní situaci |
| [Mietwucher-Rechner](https://www.iamexpat.de/housing/real-estate-news/new-calculator-finds-22000-cases-rent-exploitation-german-cities) | Německo, strana Die Linke | Porovná nájem s místním indexem a umožní podat podnět úřadu | Poučení o nezávislosti: nástroj politické strany je sám politický akt |
| [Referenční mřížka nájmů](https://be.brussels/en/housing/rental/lease-contracts/reference-rent-price-how-determine-fair-rental-value) | Belgie, region Brusel | Orientační referenční nájem pro konkrétní byt, pro strany nezávazný | Stejné postavení jako česká cenová mapa |
| [WatKostStuderen](https://www.erasmusmagazine.nl/en/?p=182948) | Nizozemsko, Nibud | Studenti si zmapují příjmy a výdaje | Nezávislý institut jako provozovatel nástroje pro mladé |
| [Poprvé nájem, nebo koupě](https://wijzeringeldzaken.nl/uit-huis-gaan/voor-het-eerst-huren-of-kopen/voor-het-eerst-huren-of-kopen.pdf) | Nizozemsko, Wijzer in geldzaken | Průvodce prvním bydlením: koupit, nebo najmout, maximální nájem, příspěvek, rezerva | Struktura a tón lekcí finanční gramotnosti |

Tři poznámky k tabulce:

- **Británie ukazuje celý ekosystém.** Poradna Citizens Advice vlastní kalkulačku nemá a odkazuje na MoneyHelper. Jeden nezávislý nástroj tak slouží i ostatním poradnám.
- **H+T Index mění obraz dostupnosti.** Podle jeho autorů je při měřítku 30 % příjmu na bydlení dostupných 55 % amerických čtvrtí. Se započtením dopravy jich zbude 26 %.
- **Nájemní nástroje stojí na regulaci, kterou Česko nemá.** Paříž i Berlín kontrolují nájem proti závaznému limitu. V Česku jde říct jen „jsi nad mediánem pro tuhle obec“, ne „tohle je nezákonné“.

## Vyzkoušeno: průchod nástroji

Bankovní kalkulačky odpovídají na otázku „kolik mě bude stát tenhle úvěr“ a končí nabídkou hovoru. Žádná z šesti nepracuje s místními cenami a žádná nezmiňuje nájem jako možnost.

Postup: u každé stránky se po načtení prošla pole, výstupy, výzvy k akci a požadované údaje. Co průchod nepokryl, shrnuje [Omezení rešerše](#omezení-rešerše).

### České banky

| Banka | Na co se ptá | Co vrátí | Čím končí |
| --- | --- | --- | --- |
| [Komerční banka](https://www.kb.cz/cs/ostatni/kalkulacky/hypotecni-kalkulacka) | Formulář se nenačetl; podle stránky cena nemovitosti, výše úvěru, splatnost | Splátka, sazba, celkové náklady | „Zavoláme vám“, schůzka na pobočce |
| [Česká spořitelna](https://www.csas.cz/cs/osobni-finance/hypoteky/hypotecni-kalkulacka) | Formulář se nenačetl; podle náhledu cena nemovitosti, výše úvěru, splatnost, fixace | Slibuje splátku a orientačně i výši úvěru, na kterou člověk dosáhne | Telefon, e-mail, žádost v aplikaci |
| [MONETA](https://www.moneta.cz/kalkulacky/na-jakou-hypoteku-dosahnu) | Čistý měsíční příjem, stávající splátky, spolužadatel | Maximální výše hypotéky a tři způsoby, jak ji zvýšit | „Sjednat online“, „Zavolejte mi“ |
| [Raiffeisenbank](https://www.rb.cz/osobni/hypoteky/hypotecni-kalkulacka?ng=1) | Formulář se nenačetl; nejdřív volba typu hypotéky | Slibuje splátku a nabídku sazby s garancí 30 dní | Přechod do sjednávací aplikace |
| [Air Bank](https://www.airbank.cz/produkty/hypoteka/) | Výše úvěru, splatnost, fixace, pojištění, vlastní rezerva; druhá záložka „Dosáhnu na hypotéku?“ | Splátka, pojistné, sazba; výpočet ke stažení | „Chci hypotéku“, „Zavolejte mi“ |
| [Fio banka](https://www.fio.cz/bank-services/loans/mortgage-calculator) | Dvanáct polí včetně příjmu, věku a měsíčních výdajů | Stránka výstup nepopisuje | Kontakt na hypoteční specialisty |

### Portály a zprostředkovatelé

| Nástroj | Na co se ptá | Co vrátí | Co chce na oplátku |
| --- | --- | --- | --- |
| [Kurzy.cz, kalkulačka hypotéky](https://www.kurzy.cz/hypoteky/kalkulacka-hypoteky/) | Výše, sazba, splatnost | Splátka a tabulka sedmi bank | Pro individuální výpočet jméno, telefon a PSČ; údaje dostane i zprostředkovatel Partners Financial Services |
| [Banky.cz](https://www.banky.cz/hypotecni-kalkulacka/) | Úvěr, vlastní zdroje, splatnost, účel | Nejlepší úrok, splátka, daňová úspora | Podrobný výpočet až po ověření telefonu kódem z SMS, nabídky chodí e-mailem |
| [Hyponamiru](https://www.hyponamiru.cz/casto-kladene-dotazy/jak-zjistim-jak-velkou-pujcku-si-mohu-vzit/) | Příjem, výdaje, splatnost | Orientační úvěr | Zprostředkovatel; cílem je „předschválená hypotéka do 24 hodin“ |
| [Ušetřeno.cz](https://www.usetreno.cz/hypoteky/hypoteka-kalkulacka/) | Příjem, složení domácnosti, výdaje | Možná měsíční splátka | Srovnání a sjednání; otevřeně vysvětluje metodu banky na příkladu |
| [Finance.cz, jakou splátku si mohu dovolit](https://www.finance.cz/kalkulacky/mozna-splatka-uveru/) | Čistý příjem, výdaje domácnosti, pravidelné platby, splátky, velikost rezervy | Maximální bezpečná splátka | Nic; nejblíž přístupu tohoto návrhu, jen bez místních cen a bez plánu |
| [Měšec.cz, odhad ceny bytu](https://www.mesec.cz/kalkulacky/odhad-ceny-nemovitosti) | Adresa a parametry bytu | Cena až po odeslání | Jméno, e-mail a telefon; formulář běží u třetí strany a stránka neříká, kdo kontakt dostane |
| [Banky.cz, příspěvek na bydlení](https://www.banky.cz/clanky/kalkulacka-prispevku-na-bydleni/) | Příjem, náklady, počet osob, typ bydlení, velikost obce | Nárok a výše příspěvku | Nic; počítá ale podle pravidel roku 2025, ačkoli stránka sama uvádí, že dávku od října 2025 nahradila nová |

### Veřejné a nezávislé nástroje

| Nástroj | Jak se používá | Čím se liší |
| --- | --- | --- |
| [Cenová mapa nájemného MF](https://mf.gov.cz/cenova-mapa-najemneho) | Výběr dispozice, najetí na území ukáže nájemné za m², klik otevře tabulku s mediánem a krajními hodnotami | Data jsou ke stažení v XLSX včetně historie od února 2019; poslední mapa je z listopadu 2026 |
| [Kalkulačka dojíždění Matěje Macháče](https://www.estav.cz/cz/9425) | Cena nemovitosti a vzdálenosti do práce, školy a k rodině | Sčítá náklady na palivo a čas za mnoho let a staví je proti rozdílu v ceně |
| [MoneyHelper, Británie](https://mortgage-affordability-calculator.moneyhelper.org.uk/) | Čtyři kroky: roční plat, čistý měsíční příjem, další příjmy, druhý žadatel | U polí je rozbalovací „Proč to potřebujeme?“; žádný kontakt, žádné produkty, žádní poskytovatelé |
| [Wijzer in geldzaken, Nizozemsko](https://wijzeringeldzaken.nl/uit-huis-gaan/voor-het-eerst-huren-of-kopen/voor-het-eerst-huren-of-kopen.pdf) | Sedm kroků od „koupit, nebo najmout“ po finanční rezervu | Odkazuje jen na nástroje veřejných institucí: kontrolu nájmu, kalkulačku příspěvku, kalkulačku rezervy od Nibudu |
| [H+T Index, USA](https://cnt.org/node/37) | Mapy nákladů na bydlení a dopravu až na úroveň čtvrtí | Pokrývá 917 metropolitních oblastí a 94 % obyvatel USA |
| [Test nájmu, Paříž](https://www.service-public.gouv.fr/particuliers/vosdroits/R56280?lang=en) | Simulátor provozuje město, státní portál na něj odkazuje | Spojení státního rozcestníku s městským nástrojem |

### Co z průchodu plyne

- **Banky začínají od ceny nemovitosti.** Člověk ji musí znát předem. Návrh začíná od člověka a místní cenu doplní nástroj sám.
- **Nájem jako možnost nikde není.** Slovo se objevuje jen ve spojení „hypotéka na pronájem“.
- **Každý průchod končí obchodní výzvou.** U portálů se za podrobný výsledek platí telefonním číslem.
- **Pravidla vysvětluje každý jinak.** MONETA uvádí strop splátek 45 % čistého příjmu a připisuje ho ČNB. Podle ČNB je tento limit vypnutý, banky si ho tedy drží samy. Pro běžného člověka je to nečitelné.
- **Kalkulačky stárnou.** Kalkulačka příspěvku na bydlení počítá dávku, která už v té podobě neexistuje.

Co navíc převzít:

- **„Proč se ptáme“ u každého pole**, podle MoneyHelperu.
- **„Jak tě uvidí banka“ jako otevřený výpočet.** Ušetřeno.cz ukazuje, že jde vysvětlit na jednom příkladu: příjem minus násobek životního minima minus výdaje.
- **Tři způsoby, jak výsledek zlepšit**, podle MONETY. Je to zárodek části „co teď“.
- **Rezerva jako vstup**, podle Finance.cz.
- **Trend nájmů v obci** z historie cenové mapy, která je volně ke stažení.
- **Datum platnosti u každého výpočtu**, aby nástroj nedopadl jako kalkulačka příspěvku.

## Vládní weby v ČR a stack nástroje

Stát má vlastní design systém s hotovými komponentami pro web. Nástroj postavený na něm vypadá jako státní služba a dá se převzít bez přepisu, proto je to pro návrh nejdůležitější nález.

Co rešerše zjistila:

- **Design systém gov.cz** spravuje Digitální a informační agentura. Komponenty jsou Web Components distribuované přes npm, s obaly pro React, Angular a Vue, a fungují i v čistém HTML ([dokumentace pro vývojáře](https://designsystem.gov.cz/zaciname/for-developers)).
- **Nové weby státu ho mají dodržovat.** DIA ho ukázala na webu edoklady.gov.cz a podle něj byl přepracován i web justice.cz ([Lupa.cz](https://www.lupa.cz/clanky/nove-weby-statu-musi-dodrzet-jednotny-design-jednotnost-neznamena-jednotvarnost-chvali-experti/)).
- **Obsahové weby úřadů běží na redakčních systémech.** ČNB si například zadávala web na Drupalu, tedy v PHP ([zadávací dokumentace ČNB](https://ezak.cnb.cz/document_19997/b588fc534185661d7c3c36d99f6b7379-zadavaci-dokumentace-pdf)).
- **Co běží na hrad.cz a kde jsou státní weby hostované, se nepodařilo zjistit.** Je to otázka na pořadatele.

Co z toho plyne:

- **TypeScript a komponenty design systému gov.cz.** PHP dává smysl tam, kde je potřeba server. Návrh server nechce, protože odpovědi se na něj nemají posílat.
- **Výstupem je statický balíček.** Dá se nasadit samostatně nebo vložit do stránky libovolného redakčního systému, včetně Drupalu. Na technologii hostitelského webu tím přestane záležet.
- **Přístupnost je povinnost, ne bonus.** Weby veřejného sektoru se řídí zákonem o přístupnosti. Přesné požadavky je potřeba ověřit, komponenty design systému s tím pomáhají.
- **Vzhled státní služby je dvojsečný.** Zvyšuje důvěryhodnost u části lidí a snižuje ji u těch, kdo státu nevěří. Stojí za otestování na cílové skupině.

## Zdroje

Odkazy na jednotlivé nástroje jsou přímo v tabulkách. K tomu:

- [Mortgage affordability calculator, MoneyHelper](https://www.moneyhelper.org.uk/en/homes/buying-a-home/mortgage-affordability-calculator)
- [Calculate your monthly mortgage payments, Citizens Advice](https://www.citizensadvice.org.uk/housing/moving-and-improving-your-home/mortgage-calculator/)
- [Housing Plus Transportation Affordability Indices, OECD/ITF](https://www.oecd.org/en/publications/housing-plus-transportation-affordability-indices_a1fc9b79-en.html), k použití indexu mimo USA
- [Cenová mapa nájemného: infografika a tabulkové výstupy, MF](https://www.mf.gov.cz/cs/rozpoctova-politika/podpora-projektoveho-rizeni/cenova-mapa/cenova-mapa-infografika)
- [Design systém gov.cz: použití v čistém HTML](https://designsystem.gov.cz/zaciname/developers/html)
