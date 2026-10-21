# Lokální a globální záznamy

Původně týmy evidovaly metadata převážně samostatně. Stejné osoby, obce, profese nebo témata se opakovaly napříč soubory a vyskytovaly se i duplicity způsobené překlepy či odlišným zápisem. Globální metadata byla zavedena pro společné využití a analýzu vztahů mezi soubory; lokální metadata zachovávají prostor pro týmovou práci a interpretaci.

| Operace | Výsledek |
|---|---|
| Lokální slučování | Více lokálních záznamů se sloučí do jednoho lokálního záznamu; příslušné vazby se převedou. |
| Globální slučování | Jeden nebo více lokálních záznamů se převede do jednoho globálního záznamu. Podle podporovaného postupu se použije existující globální záznam nebo vznikne nový; vazby se přesměrují. |
| Striktní globální slučování | Více globálních záznamů se sloučí do jednoho globálního záznamu. V současné aplikaci je tento nástroj dostupný pro globální identity. |
| Propojení identity | Lokální identita se odkazuje na globální pomocí `global_identity_id`; lokální identita nezaniká. |

Identita je zvláštní případ: týmy mohou mít rozdílné údaje či interpretace téže osoby. Nástroj označovaný u lokálních identit jako globální slučování proto provádí **propojení** s globální identitou: lokální záznam zůstává zachován a jeho odborný popis se automaticky nepřepisuje. V aktuálních formulářích se účastníci dopisu vybírají z lokálních identit; propojení na globální osobu je samostatná operace.

Striktní globální slučování identit naproti tomu skutečně slučuje samotné globální identity. Nezaměňujte jej s běžným propojením lokální identity.

Viz [slučování](Scholar-merging) a [historie a technický návrh](Developer-data-design).
