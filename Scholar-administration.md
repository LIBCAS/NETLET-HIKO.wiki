# Správa týmu

Správa uživatelů je dostupná na `/users` pro role s oprávněním `manage-users`. Role měňte pouze prostřednictvím pověřeného administrátora podle pravidel týmu. Současná technická role developer má rovněž toto oprávnění; nejde o samostatné badatelské oprávnění.

1. Otevřete seznam uživatelů ve správném tenantovi.
2. U nového účtu zadejte jméno, e-mail a odpovídající roli. E-mail musí být v tomto tenantovi jedinečný.
3. Zajistěte nastavení hesla prostřednictvím obnovy hesla nebo dohodnutého správcovského postupu. Vytvoření účtu samo neprokazuje doručení pozvánky ani neukazuje automaticky jeho heslo.
4. U existujícího účtu změňte potřebné údaje a aktivitu. Deaktivaci použijte k odebrání přístupu bez běžného mazání historie týmu.
5. Zkontrolujte uložení a přístup uživatele. Účty v dalších tenantech se spravují zvlášť.

[Tabulka rolí](Access-and-collaboration) ukazuje základní rozdíly. Technickou roli developer přidělujte jen po dohodě se správcem projektu.

Na `/app` lze s příslušným oprávněním měnit český a anglický zobrazovaný název aplikace. Tím se nemění doména ani databázový prefix. Založení nového tenanta, změna domény, běh záloh a konfigurace externích služeb patří správci infrastruktury či vývojáři.

Před zásahy do globálních číselníků ověřte jejich [sdílený význam](Local-and-global-records). Přehledy na `/data` mají další podmínky: ruční odeslání je určeno aktivním administrátorům.
