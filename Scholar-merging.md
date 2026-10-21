# Slučování a propojování záznamů

Sloučení mění vazby a odstraňuje nahrazované záznamy. Před potvrzením zkontrolujte náhled a výsledné hodnoty. Uživatel nemá univerzální tlačítko pro obnovení celého původního stavu.

| Entita | Lokální operace | Globální operace |
|---|---|---|
| Geografické místo | více lokálních duplicit → jeden záznam | přesun/sloučení do globálního místa |
| Místo uložení | více lokálních duplicit → jeden záznam | přesun/sloučení; změna odkazů dochování |
| Klíčové slovo | více lokálních duplicit → jeden záznam | přesun/sloučení; vazby dopisů a kategorie |
| Profese | více lokálních duplicit → jeden záznam | přesun/sloučení; vazby identit a kategorie |
| Identita | více lokálních duplicit → jeden záznam | propojení lokální identity s globální, lokální záznam zůstává |
| Dopis | ruční sloučení právě dvou dopisů | nepodporováno |

## Doporučený postup pro metadata

1. Nejdříve proveďte [kontrolu konzistence](Scholar-data-quality).
2. Ze seznamu entity otevřete lokální sloučení (`/places/local-merge` apod.). Potřebujete správu metadat.
3. Nastavte nabízená kritéria a prahy podobnosti. Přečtěte dostupného průvodce.
4. V navržené skupině ověřte, že všechny vybrané položky označují totéž. Vyberte zachovávaný záznam a hodnoty výsledných polí podle nabídky.
5. Zkontrolujte náhled, potvrďte skupinu a ověřte výsledek i odkazy z dopisů nebo identit.
6. Pro přesun/sloučení s globálními daty otevřete globální sloučení. Je třeba správa uživatelů. Vyberte existující globální cíl, případně nabízené vytvoření globálního záznamu; posuďte také kategorii či typ.

## Identity

Lokální sloučení řeší kromě jmen i vazby dopisů, poznámky a přiřazená metadata. Při globálním propojení vyberte společnou identitu a zkontrolujte význam vazby. Není to automatický přenos všech lokálních údajů do společného záznamu.

Samostatný nástroj `/identities/global-strict-merge` pracuje se samotnými globálními identitami. Používejte jej pouze po kontrole nabízených kritérií a náhledu, s vědomím dopadu na propojené tenanty. Není náhradou lokálního sloučení.

V tomto nástroji nejprve vyfiltrujte globální identity nebo spusťte hledání kandidátů podle nabízených kritérií podobnosti jmen a životních dat. Vyberte skupinu, otevřete náhled, určete zachovávanou identitu a vyberte výsledné jednotlivé i vícenásobné hodnoty. Před provedením ověřte také odkazy na lokální identity jiných týmů. Provádění vyžaduje vlastnictví globálního zámku; po jeho ztrátě znovu ověřte stav před pokračováním.

## Dva dopisy

Na `/letters/merge` vyberte primární a sekundární lokální dopis. Tento starší nástroj nemá výběr výsledné hodnoty pro každé pole jako novější průvodci metadaty: používá pevná pravidla pro vybraná číselná/textová pole, jazyky a JSON údaje a převádí média s odlišnými názvy souborů. Sekundární dopis se odstraní. **Úplné zachování všech vztahů není zajištěno**: tento controller výslovně nepřevádí všechny vazby účastníků, míst, klíčových slov ani samostatných dochování. Před použitím proto se správcem ověřte zálohu a konkrétní závislosti obou dopisů. Nástroj vyžaduje správu metadat. Po dokončení zkontrolujte výsledná pole i vazby.
