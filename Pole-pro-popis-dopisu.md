<h2>Data</h2>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>YEAR</td>
            <td>formát YYYY, pokud je neznámé, není třeba vyplňovat pokud je zaškrtnuté pole „date is range“, jde o počáteční datum</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>MONTH</td>
            <td>formát MM, (takže např. 1, ne 01), pokud je neznámé, není třeba vyplňovat pokud je zaškrtnuté pole „date is range“, jde o počáteční datum</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DAY</td>
            <td>formát DD, (-> 1, ne 01), pokud je neznámé, není třeba vyplňovat pokud je zaškrtnuté pole „date is range“, jde o počáteční datum</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DATE AS MARKED ON LETTER</td>
            <td>Datum, jak bylo zapsáno v dopise, v libovolné podobě</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DATE IS RANGE</td>
            <td>Zaškrtnout, pokud je datum potřeba uvádět v rozmezí – po zaškrtnutí by se zobrazí možnost vyplnit konečná data (předchozí pole pro YEAR / MONTH / DAY jsou pak použitá jako počáteční data)</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>YEAR 2</td>
            <td>formát YYYY
                pokud je zaškrtnuté pole „date is range“, jde o konečné datum</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>MONTH 2</td>
            <td>formát MM
                pokud je zaškrtnuté pole „date is range“, jde o konečné datum</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DAY 2</td>
            <td>formát DD
                pokud je zaškrtnuté pole „date is range“, jde o konečné datum</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>INFERRED DATE</td>
            <td>zaškrtnout, pokud datum není explicitně uvedeno, ale dá se odvodit z dalších informací</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>UNCERTAIN DATE</td>
            <td>zaškrtnout, pokud datum není jisté</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>APPROXIMATE DATE</td>
            <td>zaškrtnout, pokud je datum jen přibližné</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>NOTES ON DATE</td>
            <td>Např. způsob, jakým bylo odvozené datum nebo která část data je nejistá.
            </td>
            <td>emlo</td>
        </tr>
    </tbody>
</table>
<h2>Autoři</h2>
<p>
    Pole AUTHOR a AUTHOR AS MARKED jsou sdružená a opakovatelná.
</p>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>AUTHOR</td>
            <td>Vybrat ze seznamu. Řazené podle abecedy. Kliknutím na ikonku šipky se aktualizuje seznam osob (takže je možné současně v druhém okně přidávat osoby). Vybírat primární formu jména.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>AUTHOR AS MARKED</td>
            <td>Autorovo jméno tak, jak je uvedené v dopise</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>AUTHOR INFERRED</td>
            <td>Zaškrtnout, pokud autor není explicitně uvedený, ale dá se odvodit z dalších informací</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>AUTHOR UNCERTAIN</td>
            <td>Zaškrtnout, pokud je autor dopisu nejistý</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>NOTES ON AUTHOR</td>
            <td>Vyplnit libovolně</td>
            <td>emlo</td>
        </tr>
    </tbody>
</table>
<h2>
    Příjemci
</h2>
<p>
    Pole RECIPIENT, RECIPIENT AS MARKED a RECIPIENT SALUTATION jsou sdružená a opakovatelná.
</p>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>RECIPIENT</td>
            <td>Vybrat ze seznamu. Řazené podle abecedy. Kliknutím na ikonku šipky se aktualizuje seznam osob. Vybírat primární formu jména.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>RECIPIENT AS MARKED</td>
            <td>Jméno příjemce tak, jak je uvedené v dopise</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>RECIPIENT SALUTATION</td>
            <td>Oslovení příjemce tak, jak je uvedené v dopise</td>
            <td>ne</td>
        </tr>
        <tr>
            <td>RECIPIENT INFERRED</td>
            <td>Zaškrtnout, pokud není příjemce explicitně uvedený, ale dá se odvodit z dalších informací</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>RECIPIENT UNCERTAIN</td>
            <td>Zaškrtnout, pokud je autor dopisu nejistý</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>NOTES ON RECIPIENT</td>
            <td>Vyplnit libovolně</td>
            <td>emlo</td>
        </tr>
    </tbody>
</table>

<h2>
    Místo odeslání
</h2>
<p>
    Pole ORIGIN a ORIGIN AS MARKED jsou sdružená a opakovatelná.
</p>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>ORIGIN</td>
            <td>Vybrat ze seznamu. Řazené podle abecedy. Kliknutím na ikonku šipky se aktualizuje seznam míst. Vybírat primární formu jména.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>ORIGIN AS MARKED</td>
            <td>Název místa tak, jak je uvedený v dopise</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>ORIGIN INFERRED</td>
            <td>Zaškrtnout, pokud není místo explicitně uvedeno, ale dá se odvodit z dalších informací</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>ORIGIN UNCERTAIN</td>
            <td>Zaškrtnout, pokud je místo nejisté</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>NOTES ON ORIGIN</td>
            <td>Vyplnit libovolně</td>
            <td>emlo</td>
        </tr>
    </tbody>
</table>
<h2>
    Místo určení
</h2>
<p>
    Pole DESTINATION a DESTINATION AS MARKED jsou sdružená a opakovatelná.
</p>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>DESTINATION</td>
            <td>Vybrat ze seznamu. Řazené podle abecedy. Kliknutím na ikonku šipky se aktualizuje seznam míst. Vybírat primární formu jména.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DESTINATION AS MARKED</td>
            <td>Název místa tak, jak je uvedený v dopise</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DESTINATION INFERRED</td>
            <td>Zaškrtnout, pokud není místo explicitně uvedeno, ale dá se odvodit z dalších informací</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DESTINATION UNCERTAIN</td>
            <td>Zaškrtnout, pokud je místo nejisté</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>NOTES ON DESTINATION</td>
            <td>Vyplnit libovolně</td>
            <td>emlo</td>
        </tr>
    </tbody>
</table>
<h2>
    Popis obsahu dopisu
</h2>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>LANGUAGES</td>
            <td>Vybrat ze seznamu, je možné vybrat více hodnot. Seznam je vždy v angličtině.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>KEYWORDS</td>
            <td>Vybrat ze seznamu. Klíčová slova se zobrazují v primárním jazyce databáze. Kliknutím na ikonku šipky se seznam aktualizuje.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>ABSTRACT</td>
            <td>Volný text</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>INCIPIT</td>
            <td>Přepis první věty nebo prvních deseti slov bez počátečního oslovení</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>EXPLICIT</td>
            <td>Přepis poslední věty nebo posledních deseti slov bez závěrečného rozloučení</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>PEOPLE MENTIONED</td>
            <td>Vybrat ze seznamu. Řazené podle abecedy. Kliknutím na ikonku šipky se aktualizuje seznam osob. Vybírat primární formu jména.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>NOTES ON PEOPLE MENTIONED</td>
            <td>Vyplnit libovolně</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>NOTES ON LETTER for public display</td>
            <td>Volný text, který se zobrazí návštěvníkovi v detailu dopisu</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>EDITORS‘ NOTES</td>
            <td>Poznámka, která se zobrazí pouze editorům, návštěvník ji neuvidí.</td>
            <td>emlo</td>
        </tr>
    </tbody>
</table>
<h2>
    Související zdroje
</h2>
<p>
    Obě pole jsou sdružená a opakovatelná
</p>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>RELATED RESOURCE NAME</td>
            <td>Název odkazovaného zdroje, např. ‚Printed copy (Tamizey de Larroque) on the Internet Archive‘.</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>RELATED RESOURCE URL</td>
            <td>Celá permanentní URL odkazovaného zdroje (včetně protokolu – https atd.). Není povinné, pokud jde např. o tištěnou kopii.</td>
            <td>emlo</td>
        </tr>
    </tbody>
</table>
<h2>
    Exempláře dopisu
</h2>
<p>
    Všechna následující pole jsou sdružená a opakovatelná. (Jedna skupina označuje jednu kopii dopisu.)
</p>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>LETTER Number</td>
            <td>Pokud nebude mít daná korespondence určené vlastní číslování, je nepovinné</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>MS MANIFESTATION</td>
            <td>
                Vybrat ze seznamu:
                <ul>
                    <li>Extract (E)</li>
                    <li>MS Copy (S)</li>
                    <li>MS Draft (D)</li>
                    <li>MS Letter (ALS)</li>
                    <li>Other (O)</li>
                    <li>Printed (P)</li>
                </ul> 
            </td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>DOCUMENT TYPE</td>
            <td>
                Vybrat ze seznamu:
                <ul>
                    <li>Calling Card</li>
                    <li>Greeting Card</li>
                    <li>Invitation Card</li>
                    <li>Letter</li>
                    <li>Picture postcard</li>
                    <li>Postcard</li>
                    <li>Telegram</li>
                    <li>Visiting Card</li>
                </ul>
            </td>
            <td>ne</td>
        </tr>
        <tr>
            <td>PRESERVATION</td>
            <td>
                Vybrat ze seznamu:
                <ul>
                    <li>carbon copy</li>
                    <li>copy</li>
                    <li>draft</li>
                    <li>original</li>
                    <li>photocopy</li>
                </ul>
            </td>
            <td>ne</td>
        </tr>
        <tr>
            <td>TYPE OF COPY</td>
            <td>
                Vybrat ze seznamu:
                <ul>
                    <li>handwritten</li>
                    <li>typewritten</li>
                </ul>
            </td>
            <td>ne</td>
        </tr>
        <tr>
            <td>NOTES ON MANIFESTATION</td>
            <td>Vyplnit libovolně</td>
            <td>ne</td>
        </tr>
        <tr>
            <td>REPOSITORY</td>
            <td>V našeptávači se zobrazí hodnoty samostatně zadané v Místech uložení, dají se přepsat (kliknutím na ikonku vedle se aktualizuje jak se seznam repozitářů, tak archivy a sbírky)</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>ARCHIVE</td>
            <td>V našeptávači se zobrazí hodnoty samostatně zadané v Místech uložení, dají se přepsat</td>
            <td>emlo</td>
        </tr>
        <tr>
            <td>COLLECTION</td>
            <td>V našeptávači se zobrazí hodnoty samostatně zadané v Místech uložení, dají se přepsat</td>
            <td>ne</td>
        </tr>
        <tr>
            <td>SIGNATURE</td>
            <td>Vyplnit libovolně</td>
            <td>ne</td>
        </tr>
        <tr>
            <td>NOTE ON LOCATION</td>
            <td>Vyplnit libovolně</td>
            <td>ne</td>
        </tr>
    </tbody>
</table>
<h2>
    Ostatní pole
</h2>
<table>
    <tbody>
        <tr>
            <td>Pole</td>
            <td>Popis</td>
            <td>EMLO</td>
        </tr>
        <tr>
            <td>Copyright</td>
            <td>
Určené např. pro data převzaté odjinud, vyplnit libovolně, 
            </td>
            <td>ne</td>
        </tr>
        <tr>
            <td>DESCRIPTION</td>
            <td>Kliknutím na ikonku se na základě vyplněných údajů vygeneruje název dopisu, který je potřeba zkontrolovat. Je to název, který se bude zobrazovat návštěvníkům v detailu dopisu. Forma je „DD. MM. YYYY Autor (Origin) to Recipient (Destination)“, např. 16. 3. 1992 Schaller, Klaus (Bochum) to Blekastad, Milada (Oslo)</td>
            <td>ne</td>
        </tr>
        <tr>
            <td>STATUS</td>
            <td>Veřejné statusy se budou zobrazovat návštěvníkům, soukromé jen editorům.</td>
            <td>ne</td>
        </tr>
    </tbody>
</table>

