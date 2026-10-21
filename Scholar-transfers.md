# Přenos dopisů mezi tenanty

Nástroj `/inter-tenant-transfers` je určen uživatelům se správou uživatelů. Přenos vytváří kopie v cílovém tenantovi; zdrojové dopisy se tímto postupem nemažou.

1. Ve zdrojovém tenantovi vyfiltrujte požadované dopisy v seznamu a vyberte cílový tenant pro přenos. Výchozí limit jedné žádosti je 200 dopisů; konfigurace jej může měnit.
2. Projděte náhled a odešlete žádost.
3. Oprávněný uživatel cílového tenanta otevře příchozí žádost. Zkontroluje dopisy i potřebná metadata.
4. Namapuje identity, místa, klíčová slova a místa uložení na vhodné cílové položky. Kde je to vhodné, použije náhled a zkopírování chybějící závislosti. Typy osob/institucí a míst uložení musí odpovídat.
5. Průběžné mapování lze uložit. Před schválením je nutné vyřešit všechny vyžadované vazby a případné výstrahy.
6. Cílový tým žádost schválí nebo zamítne; zdrojový tým může dosud čekající žádost zrušit podle nabídky.
7. Po dokončení ověřte nové dopisy, vazby, dochování a média v cílovém tenantovi.

Kopírované závislosti mohou vzniknout už během přípravy, před finálním schválením dopisů. Neprovádějte opakované kopírování bez kontroly existujících položek. Chybějící soubory či neplatné mapování mohou přenos zastavit; po chybě nejprve prohlédněte stav žádosti a kontaktujte správce.

Stejný číselný identifikátor ve dvou tenantech nepředstavuje automaticky tutéž osobu nebo místo. Mapování je odborný krok, nikoli pouhé přepsání ID.
