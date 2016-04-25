# Spuštění 

Program se spustí souborem _STDCR_monitor.exe_. Po spuštění se zobrazí hlavní menu aplikace, kde jsou podmenu jednotlivých testů viz. obrázek. 

![hlavni_menu](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/hlavni_menu.png)

# Připojení stimulátoru

Stimulátor se připojí vybráním konkrétního portu, na kterém je stimulátor připojen a stisknutím tlačítka _CONNECT_ se aplikace spojí se stimulátorem. Připojení se nachází v _MAIN MENU_.

# Vkládání schémat nastavení 

Po zvolení parametrů jednotlivých testů je možnost nastavení uložit v záložce _SCHEMA_ pojmenováním nastavení a kliknutím na tlačítko _SAVE_. Uložená schémata lze pak načíst výběrem v seznamu schémat a kliknutím na tlačítko _LOAD_. Schémata, která už dále nejsou potřeba je možné smazat tlačítkem _DELETE_. 

![schema](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/ulozeni_schemat.png)

# ERP test

Na obrázku vlevo je nastavení parametrů testu, na obrázku vpravo je možnost přidávání LED diod a úprava jejich parametrů. Pro návrat z podmenu klikněte na tlačítko _BACK TO MENU_.

![erp_test](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/erp_test.png)

# BCI test 

## F-VEP test

V menu lze volit frekvenci svícení LED diod. Pro každou diodu se nastavují hodnoty samostatně.

![f-vep_test](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/f-vep_test.png)

## T-VEP test

V menu lze volit vzory svícení LED diod. Pro každou diodu se nastavují hodnoty samostatně. Délka vzoru se mění v atributu _PATTERN LENGTH_.

![t-vep_test](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/t-vep_test.png)

## C-VEP test

V menu lze volit vzor svícení LED diod a počet svítících diod. 

![c-vep_test](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/c-vep_test.png)

Pro návrat z podmenu klikněte na tlačítko _BACK TO MENU_.

# RESPONSE EXPERIMENT

Menu pro měření reakčních experimentů, volí se zde časy rozsvícení diod, čas na reakci člověka a základní fyzické vlastnosti člověka. Po spuštění testu se zobrazí menu, které je na obrázku vpravo, zde se zobrazují průběžné výsledky testu.

![response_experiment](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/response_experiment.png)

Pro návrat z podmenu klikněte na tlačítko _BACK TO MENU_.