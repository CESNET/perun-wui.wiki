## Co je potřeba dodělat ##

#### Obecně ####

- [ ] Doplnit definice všechn PerunBeans objektů z Peruna.
- [ ] Doplnit všechny metody klientského API všech manažerů.
- [ ] Namyslet obecné rozhraní ContentManažera, který bude dostupný ze session. Bude umět bindovat ``pages`` s jejich URL a dynamicky je přepínat. Momentálně existuje jen ContextListener určený pro menu a spol.
  - [ ] Asi přidat metodu pro pages onLeave/Close, která se zavolá před opuštěním stránky - např. máte "unsaved changes".
  - [ ] Možná namyslet loader pro stránky, když čekají na data (otevřeny přes URL).
- [ ] Namyslet include vlastních CSS stylů.
- [ ] Vytvořit obecný GUILoader, který získá PerunPrincipal a Configuration, vypíše chyby pokud jsou, volitelně pustí dál, když user == null / !=null / isServiceUser(). Bude přebírat asi JsonEvent událost pro definici co chce člověk dělat dál.
- [ ] Udělat vlastního správce localStorage a vyčítat z něj konfiguraci (showIds,styl,...).

#### DataGrid ####

- [ ] Používat obecného ContentManažera na buňkách s linkem k detailu objektu (jiné page)
- [ ] Namyslet správné použití ``SuggestOracle`` pro filtrování tabulek, nejlépe genericky do widgetu, dynamicky filtrovat podle všech sloupců, v nápovědě vypisovat, kterému sloupci ta hodnota je.
- [ ] Implementovat vlastní DataGridLoader widget, který bude řešit stavy prázdná tabulka, prázdné filtrování atd.

#### PerunToolBar ###

- [ ] Doplnit vlastní stylování widgetu tak, aby všechny položky uvnitř byly inline-block => nezalamovaly se (input vs. button).

