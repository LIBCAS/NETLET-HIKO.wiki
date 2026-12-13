# Tenanty a sdílená data

Tenant je samostatný pracovní prostor týmu nebo výzkumného souboru. Poznáte jej podle domény v adresním řádku. Jeden tým může pracovat ve více tenantech; stejný e-mail na více doménách neznamená jeden společný uživatelský účet.

**Lokální záznamy** patří konkrétnímu tenantovi. **Globální záznamy** jsou společné a mohou být využívány více týmy. Dopisy zůstávají lokální. Osoby a instituce, geografická místa, místa uložení, klíčová slova, profese a jejich kategorie mají lokální i globální varianty. Náboženství a národnosti jsou globální číselníky.

Globální změna může ovlivnit práci ostatních týmů. Neprovádějte proto opravu společného záznamu jen proto, aby odpovídal jedné edici, pokud by tím přestal odpovídat ostatním pramenům. Odlišné badatelské interpretace osob lze ponechat v lokálních identitách propojených se společnou identitou.

Technicky NETLET HIKO používá jednu databázi. Lokální tabulky mají prefix tenanta, například `brezina__letters`; společné tabulky například `global_places` prefix nemají. To je implementační detail, nikoli důvod považovat data jiných tenantů za volně upravitelná.

Viz [lokální a globální záznamy](Local-and-global-records), [přístupy](Access-and-collaboration) a [technická architektura](Developer-database-tenancy).
