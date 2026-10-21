# Přístupy a spolupráce

Účet a jeho role platí v konkrétním tenantovi. Základní schopnosti systému:

| Role | Čtení metadat | Vytváření a úpravy | Mazání metadat | Správa uživatelů a globálních dat |
|---|---|---|---|---|
| guest | ano | ne | ne | ne |
| contributor | ano | ano | ne | ne |
| editor | ano | ano | ano | ne |
| admin | ano | ano | ano | ano |
| developer | ano | ano | ano | ano; navíc diagnostika |

Konkrétní akce mohou mít další podmínky. Například ruční odeslání metadatového přehledu vyžaduje aktivní roli `admin`, samotné oprávnění ke správě uživatelů nestačí. Role přidělujte podle pravidel týmu prostřednictvím správce; technickou roli developer nepoužívejte jako běžné badatelské oprávnění.

## Zámky editace

Zámek omezuje souběžné změny stejného záznamu. U lokálních dat chrání spolupracovníky ve stejném tenantovi, u globálních dat i týmy v ostatních tenantech. Otevřený editor zámek průběžně obnovuje. Po odchodu z editoru se uvolní nebo po ztrátě spojení vyprší; výchozí technická platnost je 60 sekund, obnovování 15 sekund a ochranná lhůta 5 sekund.

Pokud je záznam zamčený, vyčkejte nebo kontaktujte uvedeného kolegu. Po ztrátě spojení před dalšími změnami ověřte aktuální stav. Zámek není automatické sloučení rozdílných úprav ani záruka, že neuložené změny v prohlížeči byly zapsány.

Viz [správa týmu](Scholar-administration) a [řešení potíží](Scholar-troubleshooting).
