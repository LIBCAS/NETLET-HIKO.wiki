Cesta pro uložení .json souborů pro import: 
`/storage/app/imports`

## Import letters
`php artisan hiko:import-letters`

[Stáhnout příklad letter.json (zip)](https://github.com/LIBCAS/hiko/files/11597796/letter.json.zip)

[Stáhnout příklad letter.csv (zip)](https://github.com/LIBCAS/hiko/files/11597843/letters.csv.zip)

Následující tabulka obsahuje dokumentaci pro vytváření JSON souborů pro import:

Pole | Název | Typ | Popis | Výchozí hodnota
-- | -- | -- | -- | --
created_at | Vytvořeno dne | timestamp | Datum a čas vytvoření záznamu | "0000-00-00 00:00:00"
updated_at | Aktualizováno dne | timestamp | Datum a čas poslední aktualizace záznamu | "0000-00-00 00:00:00"
date_year | Rok dopisu | int | Rok dopisu (např.: 1990, 2001, 2023) | null
date_month | Měsíc dopisu | int | Měsíc dopisu (1-2 číslice bez nuly před číslem) | null
date_day | Den dopisu | int | Den dopisu (1-2 číslice bez nuly před číslem) | null
date_marked | Datum označené v dopise | text | Datum označené v dopise | null
date_uncertain | Datum je nejisté | tinyint | Příznak, zda je datum nejisté | false
date_approximate | Datum je přibližné | tinyint | Příznak, zda je datum přibližné | false
date_inferred | Datum je odvozené | tinyint | Příznak, zda je datum odvozené | false
date_note | Poznámka k datu v dopise | mediumtext | Poznámka k datu v dopise | null
date_is_range | Datum je uvedené v rozmezí | tinyint | Příznak, zda je datum uvedené v rozmezí | false
range_year | Rok dopisu - rozmezí | int | Rok dopisu - rozmezí (např.: 1990, 2001, 2023) | null
range_month | Měsíc dopisu - rozmezí | int | Měsíc dopisu - rozmezí (1-2 číslice bez nuly před číslem) | null
range_day | Den dopisu - rozmezí | int | Den dopisu - rozmezí (1-2 číslice bez nuly před číslem) | null
author_inferred | Autor je odvozený | tinyint | Příznak, zda je autor odvozený | false
author_uncertain | Nejistý autor | tinyint | Určuje, zda je autor nejistý (např. true/false) | false
author_note | Poznámka autora | mediumtext | Poznámka autora (např. "Poznámka autora") | null
recipient_inferred | Odvozený příjemce | tinyint | Určuje, zda je příjemce odvozený (např. true/false) | false
recipient_uncertain | Nejistý příjemce | tinyint | Určuje, zda je příjemce nejistý (např. true/false) | false
recipient_notes | Poznámky příjemce | mediumtext | Poznámky příjemce (např. "Poznámky příjemce") | null
dest_inferred | Odvozené místo určení | tinyint | Určuje, zda je místo určení odvozené (např. true/false) | false
dest_uncertain | Nejisté místo určení | tinyint | Určuje, zda je místo určení nejisté (např. true/false) | false
dest_note | Poznámka místa určení | mediumtext | Poznámka místa určení (např. "Poznámka místa určení") | null
origin_inferred | Odvozené místo odeslání | tinyint | Určuje, zda je místo odeslání odvozené (např. true/false) | false
origin_uncertain | Nejisté místo odeslání | tinyint | Určuje, zda je místo odeslání nejisté (např. true/false) | false
origin_note | Poznámka místa odeslání | mediumtext | Poznámka místa odeslání (např. "Poznámka místa odeslání") | null
people_mentioned | Zmíněné osoby | int/array | ID zmíněných osob (např.: 1304, NEBO [3404,1304]) | null
copies | Manifestace a uložení | object | Manifestace a uložení | null
copies.ms_manifestation | MS manifestation (EMLO) | text | Možné hodnoty: E = Extract, M = MS Copy, D = MS Draft, ALS = MS Letter, O = Other, P = Printed | null
copies.type | Typ dokumentu | text | Možné hodnoty: calling card = Navštívenka, greeting card = Přání, invitation card = Pozvánka, letter = Dopis, picture postcard = Pohlednice, postcard = Dopisnice, telegram = Telegram, visiting card = Vizitka | null
copies.preservation | Uchování | text | Možné hodnoty: carbon copy / copy / draft / original / photocopy | null
copies.copy | Typ | text | Možné hodnoty: handwritten = rukopis, typewritten = strojopis | null
manifestation_notes | Poznámka k manifestaci | longtext | Poznámka k manifestaci (pokud není uvedeno, hodnota by měla být null) | null
copies.l_number | Číslo dopisu | longtext | Číslo dopisu (pokud není uvedeno číslo dopisu, hodnota by měla být null) | null
copies.repository | Repozitář | longtext | Repozitář (pokud není uvedeno, hodnota by měla být null) | null
copies.archive | Archiv | longtext | např.: Literární archiv Památníku národního písemnictví | null
copies.collection | Kolekce | longtext | např.: Táborský František | null
copies.signature | Podpis | longtext | např.: kp - Z. Wirth | null
copies.location_note | Poznámka o místě | longtext | např.: | null
related_resources | Související zdroje | object | Související zdroje. | null
related_resources.title | Název | longtext | Jméno. | null
related_resources.link | Odkaz | longtext | URL. | null
abstract | Abstrakt | object | Abstrakt. | null
abstract.en | Abstrakt (EN) | longtext | Abstrakt EN. | null
abstract.cs | Abstrakt (CS) | longtext | Abstrakt CS. | null
explicit | Explicit | longtext | Explicit. | null
incipit | Incipit | longtext | Incipit. | null
history | Historie | longtext | Historie. Vždy null pro import. | null
copyright | Copyright | text | Copyright. | null
languages | Jazyky | text | Jazyky. Zadejte názvy jazyků oddělené středníkem v AJ | null
notes_private | Soukromé poznámky | longtext | Poznámka pro zpracovatele. | null
notes_public | Veřejné poznámky | longtext | Veřejná poznámka. | null
status | Status | text | Status. Možné hodnoty: publish = Veřejný dopis, draft = Soukromý dopis. | null 
keywords | Klíčová slova | array | Klíčová slova. ID klíčových slov (primary keys) (např.: [2,3]). | empty
l_author | Autor | int | Autor. ID autora (primary key) (např.: 3404). | null
recipient | Příjemce | int | Příjemce. ID příjemce (primary key) (např.: 1304). | null 
authors_meta | Meta autora a příjemce | array | Meta autora a příjemce. | null
authors_meta.id | ID | int | Autor. ID autora (primary keys) (např.: 3404). | null
authors_meta.marked | Označení | text | Jméno autora použité v dopise | null
authors_meta.salutation | Oslovení | text | Oslovení příjemce | null
places_meta | Meta místa odeslání a určení | object | Meta místa odeslání a určení. | null
places_meta.id | ID | int | Místo odeslání. ID místa odeslání (primary keys) (např.: 1). | null
places_meta.type | Typ | text | Typ místa odeslání. Možné hodnoty: origin = Místo odeslání. | null
places_meta.marked | Označení | text | Jméno použité v dopise | null
places_meta.id | ID | int | Místo určení. ID místa určení (primary keys) (např.: 2). | null
places_meta.type | Typ | text | Typ místa určení. Možné hodnoty: destination = Místo určení. | null
places_meta.marked | Označení | text | Jméno použité v dopise | null

Import keywords 
`artisan hiko:import-keyword`

Import users
`artisan hiko:import-user`

Import professions
`artisan hiko:import-professions`

Import places
`artisan hiko:import-places`

Import identities
`artisan hiko:import-identities`

Import media
`artisan hiko:import-media`

Regenerate locations 
`artisan hiko:regenerate-locations`