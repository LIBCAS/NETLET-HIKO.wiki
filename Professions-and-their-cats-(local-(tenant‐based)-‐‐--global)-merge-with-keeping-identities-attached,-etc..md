## 1. Obecný přehled

Cílem řešení je sloučit lokální (tenantové) profese s globálními profesemi a současně sloučit i jejich kategorie – a to bez jakýchkoliv úprav databázové struktury (tj. bez přidávání nových sloupců). Dále chceme zajistit, aby se zachovaly vazby (pivot záznamy) mezi identitami a profesemi. Při úspěšném slučování se v pivot tabulce aktualizuje sloupec `global_profession_id` a lokální reference (`profession_id`) se vymaže (nastaví na NULL). 

---

## 2. Slučování kategorií

### 2.1 Načtení dat a jejich příprava

- **Lokální kategorie:**  
  Načtou se všechny kategorie z tenantové tabulky, která obsahuje kategorie ve formátu JSON (např. `{"cs": "novinář", "en": "journalist"}`).

- **Globální kategorie:**  
  Načtou se všechny existující kategorie z globální tabulky. Tato tabulka obsahuje kategorie, které již byly sloučeny dříve nebo jsou centrálně definované.

### 2.2 Fuzzy porovnání

- **Normalizace a úprava názvů:**  
  Pro porovnání se názvy kategorií z obou zdrojů převedou na jednotný formát (pomocí funkcí jako `strtolower`, `trim` a případně `Str::slug` pro odstranění diakritiky a mezer). Tato normalizace zajistí, že se odstraní nepatrné rozdíly v psaní.

- **Funkce `similar_text`:**  
  Pomocí této funkce se vypočítá procentuální podobnost mezi lokálním názvem a názvem z globální tabulky. Pokud je podobnost nad prahovou hodnotou (v našem případě 90 %), považuje se kategorie za shodnou.

- **Co když nedojde ke shodě:**  
  Pokud pro danou lokální kategorii nenajdeme žádnou globální, vloží se nová kategorie do globální tabulky. Takto vznikne mapping (mapa), který spojuje lokální ID kategorie s novým globálním ID. Tato mapa se poté používá při slučování profesí.

### 2.3 Výsledek slučování kategorií

- **Mapa kategorií:**  
  Výsledkem je asociativní pole, kde klíč představuje ID lokální kategorie a hodnota odpovídá ID globální kategorie.  
- **Použití v praxi:**  
  Při slučování profese se podle tohoto mapování zjistí, jaká globální kategorie odpovídá lokální profesi. Pokud lokální profese obsahuje přiřazenou kategorii, pomocí mapy se získá odpovídající globální kategorie.  
- **Aktualizace globální profese:**  
  Pokud nalezená globální profese ještě nemá přiřazenou kategorii, ale lokální profese má, dojde k aktualizaci globálního záznamu tak, aby získal odpovídající kategorii.

---

## 3. Slučování profesí

### 3.1 Načtení a příprava dat

- **Lokální profese:**  
  Všechny lokální profese se načtou z tenantové tabulky. Každá profese má uložené názvy opět ve formátu JSON s variantami například pro češtinu a angličtinu.

- **Globální profese:**  
  Načtou se všechny globální profese z centrální tabulky. Tyto profese již mohou být sloučeny nebo definovány jako referenční.

### 3.2 Normalizace názvů a fuzzy porovnání

- **Normalizace:**  
  Pro každou lokální profesi se načtou názvy pro jednotlivé jazyky (např. „cs“ a „en“). Tyto názvy se následně normalizují – pomocí `Str::slug` se odstraní speciální znaky, diakritika, mezery atd.  
  Díky tomu získáme jednotný formát, se kterým lze snadno porovnávat řetězce.

- **Porovnání s globálními profesemi:**  
  Pro každou lokální profesi se iteruje přes globální profese. Pomocí funkce `similar_text` se porovnají normalizované názvy.  
  - Porovnává se jak česká, tak anglická varianta. Pokud alespoň jedna z variant dosáhne podobnosti nad 90 %, lokální profese se považuje za shodnou s touto globální profesí.  
  - V případě, kdy je některá jazyková varianta prázdná (chybí data), se použije prázdný řetězec – takže porovnání proběhne pouze na základě dostupných údajů.

### 3.3 Co se stane při shodě nebo jejím nedostatku

- **Shoda nalezena:**  
  Pokud se najde globální profese, která odpovídá lokální profesi:
  - Kódem se vyvolá slučovací operace, kdy se všechny identity připojené k této lokální profesi aktualizují.
  - Pokud globální profese nemá přiřazenou kategorii, ale lokální profese měla (a ta byla správně mapována), pak se globální profese aktualizuje tak, aby získala tuto kategorii.

- **Shoda nenalezena:**  
  Pokud není nalezena žádná globální profese, která by se shodovala s lokální profesí (tj. fuzzy podobnost není dostatečná), lokální profese se jednoduše přeskočí.  
  - Logy zaznamenají varování, že pro konkrétní profesi nebyla nalezena shoda. To umožňuje administrátorům nebo odpovědným osobám manuálně prověřit, zda není potřeba do globální tabulky doplnit nové záznamy.

---

## 4. Aktualizace připojených profesí (Pivot záznamů)

### 4.1 Struktura pivot tabulky

V původní struktuře pivot tabulky (např. `tenant_prefix_identity_profession`) jsou uloženy vazby mezi identitami a profesemi. Tato tabulka obsahuje sloupce jako:
- `identity_id` – ID identity,
- `profession_id` – odkaz na lokální profesi,
- `global_profession_id` – odkaz na globální profesi (tento sloupec již existuje).

### 4.2 Jak dochází k aktualizaci

- **Při slučování:**  
  Jakmile se pro lokální profesi najde odpovídající globální záznam, všechny pivotové záznamy, kde je lokální profese přiřazena (tj. `profession_id` odpovídá lokálnímu záznamu), se aktualizují.
  
- **Co se aktualizuje:**  
  - **global_profession_id:** Hodnota se nastaví na ID globální profese.  
  - **profession_id:** Tato hodnota se nastaví na `null`, čímž se odstraní lokální reference.  
  - Poznámka: Nepřidáváme žádný další sloupec (jako je např. `profession_category_id`) do pivot tabulky, protože struktura databáze zůstává beze změny.

- **Výsledek:**  
  Tímto způsobem se zachová historie a vazby – identita, která byla dříve připojena k lokální profesi, je nyní přiřazena ke globální profesi. Logy zaznamenávají, jaký pivotový záznam byl aktualizován.

---

## 5. Logování a zpracování chyb

### 5.1 Logování

- **Detailní informace:**  
  V celém procesu jsou zaznamenávány informace, které usnadňují sledování průběhu slučování.  
  - Každá kontrola lokální profese (s uvedením názvů v češtině a angličtině) se zapíše do logu.  
  - Pokud dojde ke shodě a sloučení, log zaznamená ID globální profese, která byla vybrána, a identifikace, které identity byly aktualizovány.
  - V případě, že pro nějakou lokální profesi není nalezena žádná odpovídající globální profese, dojde k zápisu varovné zprávy.

### 5.2 Zpracování chyb

- **Transakce:**  
  Celý proces slučování je obalen transakcí. To znamená, že pokud dojde k chybě v průběhu slučování (například pokud by nějaký SQL dotaz selhal), všechny změny se vrátí zpět a databáze zůstane v konzistentním stavu.
- **Zprávy v případě chyby:**  
  Pokud dojde k chybě, je tato chyba zalogována spolu s popisem problému. Například chyba „Unknown column 'profession_category_id'“ by se objevila, kdyby se pokusil aktualizovat sloupec, který v tabulce neexistuje – v našem případě se to řeší tím, že místo úpravy pivotu aktualizujeme globální profesi.

---

## 6. Konkrétní use-case scénáře

### Scénář 1: Lokální profese s existující kategorií, která ještě není globálně definovaná

- **Před:**  
  Lokální profese „novinář“ s názvy `{"cs": "novinář", "en": "journalist"}` má přiřazenou lokální kategorii. V globální tabulce zatím neexistuje žádná kategorie, která by odpovídala této hodnotě.
- **Proces:**  
  - Kód načte lokální kategorii, zjistí, že v globální tabulce není odpovídající záznam, a proto vloží novou globální kategorii s danými názvy.
  - Vytvoří se mapping lokální kategorie → globální kategorie.
  - Při slučování profese „novinář“ se pomocí fuzzy porovnání zjistí, zda již existuje globální záznam. Pokud se takový záznam najde a pokud globální záznam ještě nemá kategorii, provede se aktualizace globálního záznamu, aby obsahoval nově vytvořenou kategorii.
  - Pivotové záznamy, kde byla lokální profese přiřazena, se aktualizují – identita získá `global_profession_id` a `profession_id` se nastaví na NULL.
- **Výsledek:**  
  Identita, která byla původně připojena k lokální profesi „novinář“, je nyní připojena ke globální profesi, která má přiřazenou správnou kategorii.

### Scénář 2: Lokální profese s chybějícími jazykovými daty

- **Před:**  
  Lokální profese má například pouze český název, zatímco anglická varianta chybí.
- **Proces:**  
  - Při načítání a normalizaci názvu se chybějící anglická hodnota nahradí prázdným řetězcem.  
  - Fuzzy porovnání se provádí pouze na základě českého názvu.
  - Pokud se nalezne globální profese, k níž se český název shoduje, dojde k aktualizaci pivotových záznamů.
- **Výsledek:**  
  I když anglická data chybí, identita bude správně přiřazena globální profesi na základě dostupného českého názvu.

### Scénář 3: Žádná shoda – lokální profese se přeskočí

- **Před:**  
  Například lokální profese „malíř“ / „painter“ není dostatečně podobná žádné existující globální profesi.
- **Proces:**  
  - Fuzzy porovnání nevede k nalezení shody (podobnost není nad 90 %).  
  - Proces pro tuto profesi se přeskočí, což se zaznamená do logů jako varování.
- **Výsledek:**  
  Lokální profese zůstane v databázi a nebude slučována. Administrátor může později ručně rozhodnout o jejím dalším zpracování.

### Scénář 4: Aktualizace identity–profese pivotu

- **Před:**  
  Identita byla původně připojena k lokální profesi s ID 155.
- **Proces:**  
  - Po nalezení globální profese (například s ID 16) se ve všech záznamech pivot tabulky, kde je `profession_id = 155`, nastaví `global_profession_id = 16` a `profession_id` se vymaže (nastaví na NULL).
- **Výsledek:**  
  Identita je nyní přiřazena globální profesi a zachová se historie vazby, aniž by se odstranil pivot záznam.

---

## Shrnutí

Celé řešení funguje následovně:

1. **Kategorizace:**  
   Lokální kategorie se porovnají s globálními pomocí fuzzy algoritmu založeného na `similar_text`. Pokud nedojde ke shodě, vloží se nová globální kategorie. Tím vznikne mapa, která spojuje lokální kategorie s globálními.

2. **Fuzzy porovnání názvů profesí:**  
   Lokální profese se normalizují (pomocí `Str::slug`), a následně se porovnají s globálními profesemi. Pokud alespoň jeden jazyk (čeština nebo angličtina) vykáže podobnost nad 90 %, považuje se shoda za uspokojivou.

3. **Aktualizace pivotových záznamů:**  
   Všechny identity, které byly původně připojeny k lokální profesi, jsou aktualizovány – jejich lokální reference se odstraní a místo toho se nastaví odkaz na globální profesi.

4. **Aktualizace globálního záznamu:**  
   Pokud globální profese nemá přiřazenou kategorii, ale lokální profese měla, globální záznam se aktualizuje a nastaví se mu odpovídající kategorie (podle mapování vytvořeného v prvním kroku).

5. **Logování a zpracování chyb:**  
   Každý krok je podrobně zalogován. Pokud dojde ke konfliktům nebo pokud není nalezena žádná shoda, logy informují administrátora o přesném průběhu operace. Celý proces běží v transakci, takže případná chyba vrátí databázi do původního stavu.