# Exporty a metadatové přehledy

## Exporty

V seznamech používejte dostupné tlačítko exportu. Exportní akce obvykle vyžadují správu metadat. Rozsah a formát se liší podle entity. Před dalším zpracováním ověřte hlavičky, počet řádků a to, zda export zachytil požadovaný výběr. Export odborných dat není záloha celé aplikace a jejích souborů.

Dopisy mají běžný a rozšířený export a export pro Palladio navázaný na hlavní osobnost tenanta. Pokud chybí očekávané dopisy v tomto exportu, ověřte u správce nastavení hlavní identity. Exporty metadat jsou dostupné například u identit, míst, míst uložení, profesí, klíčových slov a kategorií podle obrazovky.

Současné implementace používají zejména XLSX:

| Export | Rozsah |
|---|---|
| Dopisy, běžný a rozšířený | XLSX; respektují předané normalizované filtry seznamu. |
| Identity | XLSX; podporuje filtry včetně lokálního/globálního rozsahu a národností. |
| Geografická místa | `places.xlsx`; všechna lokální i globální místa, nikoli pouze aktuální filtr seznamu. |
| Místa uložení | `locations.xlsx`; lokální i globální položky s využitím v dopisech aktuálního tenanta. |
| Klíčová slova | `keywords.xlsx`; lokální i globální položky. |
| Profese | `professions.xlsx`; lokální profese. |
| Kategorie klíčových slov | `keywords-categories.xlsx`; podle exportu kategorií. |

U seznamů tedy nepředpokládejte automaticky „export právě zobrazených řádků“. Export kategorií profesí má ve zkoumaném kódu routu, ale chybí odpovídající metoda controlleru; nejde o ověřenou funkční možnost.

## Přehled nových metadat e-mailem

Aktivní administrátor otevře `/data`, vybere období a zvolí odeslání přehledu na vlastní e-mail. Období zahrnuje začátek a nezahrnuje konec; výchozí maximální délka je 366 dní. Jazyk zprávy odpovídá rozhraní při odeslání požadavku.

Požadavek se nejprve uloží jako čekající. Zprávu sestaví a odešle proces na serveru. Stránka ukazuje poslední doručení pro aktuální e-mail a jejich stav; potvrzení založení požadavku ještě neznamená úspěšné odeslání.

Zpráva obsahuje nově **vytvořená** metadata, nikoli přehled všech změn nebo všech dopisů: identity, místa, místa uložení, profese a kategorie, klíčová slova a kategorie. Obsahuje globální data a lokální data tenantů, ve kterých má příjemcův e-mail aktivní administrátorský účet. Neprázdné části mají přílohy XLSX.

Stejný e-mail má dostat jednu zprávu i při administrátorském působení ve více tenantech. Automatický měsíční přehled závisí na konfiguraci serveru; na testovacím prostředí může být zapnuto pouze zpracování ručních žádostí. Při déle čekajícím nebo neúspěšném požadavku kontaktujte správce.
