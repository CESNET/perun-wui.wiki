## Co je potřeba dodělat ##

### Obecně ###

- [x] Dynamické přepínání jazyka bez refreshe aplikace.
  - [x] Bereme zpět, nechceme to dynamicky, použijí se funkce GWT.
- [x] Vše se vyhodnotí v registraru, do GUI se už vrátí jen mapa důležitých objektů včetně formluáře.
  - [ ] Dořešit lepší zobrazení chyb, přechody mezi přihláškami a redirecty ven.
- [ ] Zobrazovat podané přihlášky a jejich detaily.
- [ ] Musí umět dovolit podat přihlášku za servisní identitu uživatele. To jak přihlášením identitou tak asociovaným uživatelem.
- [x] Doplnit podporu pro vykreslování widgetů ~~SELECTIONBOX~~, ~~COMBOBOX~~, ~~CHECKBOX~~, ~~RADIO~~.
- [ ] Přidat k ApplicationFormItem parametry: Widget, Visible, Editable. Type bude nyní pouze hlídat správné nastavení (předpřipravené konfigurace). Přibude typ CUSTOM.
- [x] Promyslet lepší redirect mezi přihláškami VO-Skupina případně na další externí stránky. Pozor na stripování #tagů přes federaci/konsolidátor.
 - přesměrování přihlášky vo -> skupina bude interní. Když bude v URL skupina, půjde přes VO. Jelikož se načtou všechna data, půjde se rozhodnout v GUI a uživatel může přeskočit.
- [x] Doplnit build do Jenkinse a ukázkovou aplikaci na develu. 