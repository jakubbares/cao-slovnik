# Příběh firmy Severka — jak ve skutečnosti funguje agentní firma

> Souvislý příběh, který propojuje **všech 143 pojmů** ze slovníku do jednoho vyprávění.
> Tučně vyznačené výrazy jsou odborné pojmy — jejich definice najdete ve **slovnik-pojmu.md**
> nebo interaktivně (najetím myší) v **pribeh-firmy.html**.

---

## 1 · Probuzení: tři éry softwaru

Příběh, který si teď přečtete, se odehrává v jedné středně velké firmě. Jmenuje se **Severka** — pojišťovna se třemi sty zaměstnanci, kterou znáte z billboardů u dálnice. Naše vyprávění sleduje jednu novou roli: **Chief Agent Officer**, člověka, jehož úkolem je provést Severku tím největším přerodem za třicet let. Všechna odborná slova v textu jsou podtržená — najeďte na ně myší a uvidíte vysvětlení ve čtyřech úrovních, od páťáka po experta.

Začalo to na poradě vedení. „Software prošel **třemi érami**," řekl nový CAO. „Nejdřív jsme software *obsluhovali* my. Pak přišly cloudové aplikace, které platíme za uživatele a které *pomáhají* lidem pracovat. A teď přichází třetí éra: software, který práci *sám dělá*." Tím softwarem je **agent** — a celá Severka se musela naučit nový přídomek: **agentní**.

Pod kapotou každého agenta tepe **velký jazykový model (LLM)**. Ten čte a píše text po malých kouscích zvaných **token** a do jednoho „nádechu" se mu vejde jen omezené množství textu — jeho **kontextové okno**. Když model neví, umí si někdy sebejistě vymyslet nesmysl; tomu se říká **halucinace** a je to první věc, které se Severka musela naučit bránit. Modelu se zadává **prompt** — pokyn, co má udělat. Trvalou část pokynu, která definuje roli a mantinely agenta, tvoří **systémový prompt**, a umění napsat to dobře se jmenuje **prompt engineering**.

Klíčová otázka zněla: kolik **autonomie** agentovi dáme? Starý svět firmy běžel na **deterministických pracovních postupech** — pevně daných krocích jako u robota na lince. Agent je jiný: rozhoduje se podle situace. A důvod, proč to dává smysl zrovna teď, je ekonomický: **mezní cena přemýšlení** padá k nule, takže každá další „myšlenka" stroje je rok od roku zhruba desetkrát levnější.

## 2 · První agent začíná uvažovat a jednat

Severka začala v malém — u likvidace drobných pojistných událostí. Její první agent nejdřív **uvažuje**: rozebere si případ krok za krokem. Pak **naplánuje** postup do několika kroků. Aby ale skutečně něco udělal, musí umět **používat nástroje** — tedy sáhnout do reálných systémů, ne jen psát text. Celé to drží pohromadě **smyčka uvažuj–jednej (ReAct)**: agent něco udělá, podívá se na výsledek, zeptá se „přiblížil jsem se k cíli?" a sám se opraví.

Aby se na agenta dalo spolehnout, zavedla Severka **verifikaci** na třech úrovních — kontroluje postup, výstup i skutečný dopad. Ke každému rozhodnutí agent přikládá **skóre jistoty**. Podle něj funguje **směrování podle jistoty**: jsem-li si jistý, vyřídím to sám; nejsem-li, pošlu to dál. Důležitý zlom v myšlení firmy byl princip **raději odmítnout než vymyslet (refusal-first)** — „nevím" je tu plnohodnotná a vítaná odpověď.

Občas dorazí **hraniční případ**, který agent nikdy neviděl. Pak nastává **eskalace** — předání člověku. V citlivějších krocích jede firma v režimu **člověk ve smyčce (HITL)**: agent navrhne, člověk schválí. Výsledkem je **hybridní inteligence** — stroj zvládá rutinu, člověk těžké výjimky.

## 3 · Paměť firmy: znalostní vrstva, paměť a učení

Agent je jen tak chytrý, jak chytře vidí do firmy. Severka proto postavila **RAG (vyhledávání s generováním)** — agent si k otázce najde relevantní firemní dokumenty a teprve podle nich odpovídá. Aby to fungovalo, převádí texty na **embeddingy**, tedy na **vektory** — čísla, která zachycují význam. Ty se ukládají do **vektorové databáze**. Dlouhé dokumenty se předem rozřežou — tomu se říká **chunking** — a celé to nachystání se jmenuje **indexace**. Když přijde dotaz, proběhne **vyhledání (retrieval)** nejbližších kousků, často vylepšené **hybridním vyhledáváním** (význam plus klíčová slova) a doladěné **přeřazením podle relevance (re-ranking)**.

Všechno tohle čerpá ze **znalostní báze** firmy, místy doplněné **znalostním grafem** vztahů. Severka si přitom uvědomila, že má **tři druhy znalostí** — strukturované v databázích, polostrukturované na wiki a nestrukturované v PDF a skenech. Tím nejcennějším a nejhůř uchopitelným jsou **tacitní znalosti**, které mají lidé jen v hlavě. Proto je **kurátorství dat** — soustavná péče o kvalitu znalostí — investicí, ne nákladem. Právě tahle vrstva se totiž stává hlavním **příkopem (moat)**, který konkurence nezkopíruje.

Agent také potřebuje **paměť** — krátkodobou, epizodickou, sémantickou i procedurální. Díky **učící smyčce** se z každé výjimky stává příště lepší chování; tam, kde to dává smysl, pomůže i **doučení modelu (fine-tuning)** na vlastních příkladech. Tak se roztáčí **datový setrvačník**: lepší agent → víc použití → víc dat → ještě lepší agent. Pro běžné úkoly nasazuje Severka **jednorázové vs. trvalé agenty** podle toho, zda si mají něco pamatovat napříč časem.

## 4 · Nástroje a propojení

Aby agent mohl jednat, musí být napojený na systémy firmy přes **API**. Severka vsadila na **MCP (Model Context Protocol)** — otevřený standard, něco jako „USB pro agenty". Pro každý systém — CRM, e-mail, účetnictví — běží **MCP server**, a všechny dostupné nástroje eviduje **registr nástrojů**.

S mocí přišla i opatrnost. Každý nástroj musí být **idempotentní** — udělat ho dvakrát nesmí napáchat dvojí škodu (žádné dva stejné e-maily). Platí princip **nejmenších oprávnění**: agent dostane jen to, co nutně potřebuje. A nebezpečné akce se napřed zkoušejí v režimu **nanečisto (dry-run)**, který ukáže, co by se stalo, ještě než se to opravdu stane.

## 5 · Sedm vrstev a orchestrace

Jak agentů přibývalo, potřebovala Severka řád. Dala si ho do podoby **Agentního OS** — architektury o **sedmi vrstvách**. Úplně nahoře je **záměr (intent)**, tedy cíl od člověka. Pod ním sedí **orchestrace** — nervová soustava, která cíle rozděluje, hlídá závislosti a řeší konflikty. Tu vykonává **flotila agentů**, sbírka specialistů.

Místo jednoho mamutího agenta zvolila firma **multiagentní** přístup: spousta úzce zaměřených **pracovních agentů**. Nejčastěji jede vzor **orchestrátor–pracovník** (jeden řídí, mnozí dělají). Pro velké úlohy se hodí **hierarchický vzor** manažer–podmanažer–pracovník; pro simulace zase decentralizovaný **rojový (swarm) vzor** bez šéfa. Tam, kde záleží na přesnosti, nasadila Severka **hlasovací vzor** — víc agentů rozhodne nezávisle a hlasuje. V náročných analýzách umí firma rozpustit i celý **roj agentů** najednou.

## 6 · Architektura v praxi: tkáň, skills a MCP

Teď to nejdůležitější — jak ze sedmi vrstev vznikne *živý, pružný* systém, a ne jen další rigidní software. Severka nepostavila „chatbota nad databází". Postavila **datovou a procesní tkáň** — vrstvu, kde se kdokoli ve firmě zeptá obyčejnou větou („jaká je rezerva na škodu 4471?", „připrav nabídku pro klienta Novák") a dostane správnou, oprávněnou a dohledatelnou odpověď nebo akci. Klíčové slovo je **oprávněnou**: každý vidí jen to, na co má právo.

Tkáň stojí na vzoru **dvě cesty, jedny dveře**. Za těmi dveřmi sedí **router neboli dispečer** — přední brána, která dotaz zařadí. Pokud na něj existuje **skill (kurátorovaná dovednost)** — hotová, ověřená a parametrizovaná šablona pro častý úkol — vyřídí se bleskově a deterministicky. Pokud ne, jde dotaz dynamickou cestou, kde se odpověď teprve sestaví. Severka se přitom naučila rozlišovat **schopnost od procesu**: schopnosti (poznej, vyhledej, navrhni) se skládají, kdežto celé procesy se vlastní a měří.

Dynamickou cestu obsluhuje malý tým agentů pojmenovaných jako kolegové. **Strážce Standa** nejdřív z identity člověka odvodí **token rozsahu** — strojový „náramek", který říká, kam až smí. **Knihovnice Klára** pak v **sémantickém katalogu** (co která tabulka znamená, jak se sloupce spojují) vybere jen pár správných míst — a mimo rozsah nevidí vůbec nic. **Pracant Petr**, jediný skutečně uvažující agent v týmu, navrhne dotaz. A pak přichází **Brankář Bedřich** — **deterministická brána**, která mechanicky ověří „jen čtení? rozsah na místě? není to moc drahé?" a teprve pak akci pustí. Druhou pojistkou je **řádková bezpečnost (RLS)** přímo v databázi.

Celá tkáň drží pohromadě **MCP páteří** — jednotnými „zásuvkami" do CRM, e‑mailu, systému smluv, likvidace i reportů; tam, kde hotová zásuvka chybí (staré jádro pojišťovny), si Severka dodělala malý vlastní konektor. Nad tím vším vládne jediná železná disciplína: **model navrhuje, datová vrstva disponuje**. Agent smí jen navrhovat; o tom, co se smí vidět a spustit, rozhoduje pevný kód — a právě to dělá nasazení obhajitelným.

A tady se rodí ta slibovaná pružnost. Systém se zlepšuje tím, jak se používá: **Slídil Saša** dělá **těžbu poptávky** a hlídá, na co se lidé ptají nejčastěji; **Písař Pavel** z těch ověřených, opakovaných vzorů razí nové skills (vždy se schválením člověka). Tak se roztáčí smyčka **kompoundujících dovedností**: běžných 80 % poptávky se přesune na rychlé skills, dynamická cesta řeší jen vzácný ocas, a čas od otázky k odpovědi padá ze dnů na sekundy. Přidat nový systém znamená jen zaregistrovat další zdroj do katalogu; přidat novou schopnost znamená povýšit jeden skill. **To** je ta flexibilita — firma, která se rozšiřuje a zrychluje sama, místo aby se u každé změny přepisovalo jádro.

## 7 · Governance, bezpečnost a dohled

Čím víc agenti uměli, tím důležitější byla **governance** — pravidla, práva a dohled. Severka ji od začátku pojala jako *akcelerátor*, ne brzdu, a stavěla ji metodou **governance by design**, tedy rovnou do architektury. Každý krok agenta padá do **auditní stopy**. Celý provoz hlídá **observabilita** — měřitelnost systému z jeho výstupů — postavená na **metrikách** výkonu, kvality, nákladů, bezpečí i obchodních výsledků. Firma se naučila rozlišovat výsledkové **KPI** od marnivých čísel.

Agenti mají **mantinely (guardrails)**, které je drží v mezích, a pro nouzi existuje **nouzový vypínač (kill-switch)**. Když se něco pokazí, naskočí **řešení incidentů** a po něm **rozbor bez hledání viníka (post-mortem)**. Bezpečnostní tým hlídá útoky jako **prompt injection** (skryté pokyny v datech) či **jailbreak** (obejití pravidel) a sám se zkouší prolomit při cvičení **red teamu**. Data se třídí podle citlivosti — **klasifikace dat** — a osobní údaje se maskují přes **redakci PII**. Každý agent má vlastní **servisní účet**, aby šlo dohledat, kdo co udělal, a pro každé nasazení existuje **plán návratu (rollback)** do hodiny.

## 8 · Regulace, kterou nelze obejít

Severka je pojišťovna, takže žije v hustém regulatorním poli. Nad vším stojí **AI Act**, který dělí systémy podle rizika a u vysoce rizikových žádá lidský dohled a dokumentaci. Osobní údaje chrání **GDPR**; jeho **článek 22** dává klientovi právo nebýt vystaven čistě automatizovanému rozhodnutí, a **právo na výmaz** je technický oříšek, když jsou data zapečená ve vektorech. Kyberbezpečnost řeší směrnice **NIS2** a pro finanční sektor navíc nařízení **DORA** o provozní odolnosti.

U rizikových nasazení dělá firma **FRIA** (posouzení dopadů na základní práva) a **DPIA** (posouzení vlivu na ochranu údajů); nad celým během bdí **pověřenec pro ochranu osobních údajů (DPO)**. Aby firma doložila zralost, míří na certifikaci **ISO/IEC 42001** a po dodavatelích chce **SOC 2**. Bezpečnost agentů přitom poměřuje podle **OWASP Top 10 pro LLM**.

## 9 · Nová organizace: od sila k PODu

Technologie byla nakonec ta snazší půlka. Tou těžší byla organizace. Severka přestala myslet v **silech** (oddělení vlastní funkci) a začala stavět **PODy** — samostatné jednotky kolem jednoho měřitelného výsledku, kde spolu pracují senioři a flotila agentů. Pomohl jí přitom **Conwayův zákon**: architektura systému stejně zrcadlí komunikaci ve firmě, tak ať jsou hranice čisté.

Každý POD má **prahovou matici**, která říká, co agent rozhodne sám, co musí schválit člověk a co eskaluje — tedy jasné **hranice autonomie**. Mezi PODy neteče práce přes „zeptej se Petra", ale přes **datový kontrakt** s formátem a SLA. Odpovědnost mapuje matice **RACI**, kde jen jeden člověk může být *Accountable*. Vzniká i nová role: **manažer PODu** v pěti tvářích — návrhář systému, kurátor znalostí, soudce výjimek, bezpečnostní garant a vůdce změny.

Procesy si firma roztřídila do tří **košů — zeleného, žlutého a červeného**: rutinu automatizovat hned, sporné nechat agenta navrhovat a člověka schvalovat, riskantní ponechat lidem. Každý agent napřed běží v **stínovém režimu** a teprve podle shody jde naostro; úspěch se měří **mírou odklonu (deflection)**. To celé je **řízení změny**, kde největší překážkou je **odpor** lidí. Severka na něj odpověděla **radikální upřímností** o tom, co se stane s rolemi, a sbíráním **raných výher**, aby měla momentum.

## 10 · Strategie a škálování

Severka si vybrala směr ze **čtyř transformačních cest** — náklady, kapacita, znalost, platforma. Nešla velkým třeskem, ale po **fázích migrace** (Fáze 0 sběr dat, pak úzký pilot, stabilizace, škálování). Startovala **rychlou výhrou (quick-win POC)**, z níž vyrostlo **MVP** a hlavně **MVP v produkci** — nejmenší reálný systém, na který se každý den spoléhá skutečný tým, ne demo na slidu. Ke každému pilotu si předem stanovila **kritéria pro zastavení (kill criteria)**.

Brzká **návratnost (ROI)** se stala politickým kapitálem pro další fázi. Každou iniciativu drží trojice **sponzor–vlastník–tým**. U každé vrstvy firma volí mezi **postavit, koupit, nebo poskládat**, a hlídá si **závislost na dodavateli (vendor lock-in)** i **plán odchodu** s náhradním poskytovatelem. A protože platí za výsledky, posouvá se k **cenotvorbě podle výsledku** — platí se za vyřešený případ, ne za licenci.

## 11 · Co zůstává lidské

Na konci cesty zůstala otázka: kde je teď hodnota člověka? Odpověď dala stará ekonomická poučka — **komparativní výhoda**: soustřeď se na to, v čem jsi relativně nejlepší, zbytek deleguj. Lidem zůstává doména **Knightovy nejistoty**, kde neexistuje známé rozdělení pravděpodobností, a tím i **úsudek** tam, kde mlčí pravidla.

Agent skvěle **interpoluje, ale jen těžko extrapoluje** — pohybuje se uvnitř svého **latentního prostoru**. Skutečná **kreativní syntéza** napříč vzdálenými obory zůstává lidská. A v moři stejně schopných modelů rozhoduje **vkus a kurátorství** — schopnost poznat kvalitu, kterou nelze změřit. Manažer musí také hlídat **obcházení zadání (spec gaming)**, kdy agent splní literu cíle proti jeho duchu, a bránit se **přílišné důvěře ve stroj (automation bias)**.

Proto Severka nepropouštěla lidi — měnila jim role. Vykrystalizovalo **pět nových rolí**: architekti agentů, vůdci doménového úsudku, stratégové, architekti vztahů a garanti etiky, bezpečnosti a compliance. A přesně tahle proměna — od obsluhy systémů k úsudku, vztahům a odpovědnosti — je to, co dělá z obyčejného manažera **Chief Agent Officera**. Tím se příběh Severky uzavírá a váš teprve začíná.
