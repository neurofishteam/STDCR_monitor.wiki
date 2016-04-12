# Obsah

[1. Úvod](https://github.com/neurofishteam/STDCR_monitor/wiki/Objektov%C3%BD-n%C3%A1vrh-aplikace#1-%C3%9Avod)

[2. Kontext a architektura systému](https://github.com/neurofishteam/STDCR_monitor/wiki/Objektov%C3%BD-n%C3%A1vrh-aplikace#2-kontext-a-architektura-syst%C3%A9mu)

[3. Typy informací zpracovávané systémem](https://github.com/neurofishteam/STDCR_monitor/wiki/Objektov%C3%BD-n%C3%A1vrh-aplikace#3-typy-informac%C3%AD-zpracov%C3%A1van%C3%A9-syst%C3%A9mem)

[4. Návrh systému](https://github.com/neurofishteam/STDCR_monitor/wiki/Objektov%C3%BD-n%C3%A1vrh-aplikace#4-n%C3%A1vrh-syst%C3%A9mu)


### Verze dokumentu 1.0


# 1. Úvod

Tento dokument má popisovat návrh aplikace pro nastavení parametrů stimulátoru na měření neuroinformatických experimentů. Nejprve bude popsán kontext systému a celková architektura systému. Poté následuje návrh jednotlivých podsystémů. Návrh systému slouží jako kostra pro implementaci a jako dokumentace pro jeho pozdější údržbu.

## 1.1 Účel systému

Cílem projektu je navrhnout a implementovat aplikaci pro linux, která bude umožňovat do grafického rozhraní zadávat parametry a ovládat stimulátor pro neuroinformatické experimenty vytvořený na KIV. Stimulátor je používán pro kognitivní výzkum a klinickou diagnostiku. Je vybaven generátorem signálů pro synchronizaci s počítačem, na kterém jsou zaznamenávány vyšetřované mozkové aktivity.

## 1.2 Slovníček definic, pojmů a zkratek

•	Elektroencefalografie (EEG) - diagnostická metoda pro vyšetřování mozkové aktivity. Snímajícími elektrodami může být sledován elektrický potenciál mozku. 

•	Evokované potenciály (ERP) - elektrofyziologické odpovědi centrálního nervového systému na různé druhy stimulů. 

•	Brain-computer interface (BCI) - umožňuje lidem komunikovat a ovládat vnější svět bez cesty prostřednictvím mozku a periferních nervů a svalů.

## 1.3 Odkazy na další dokumenty

•	Dokument specifikace požadavků - [Specifikace](https://github.com/neurofishteam/STDCR_monitor/wiki/Specifikace-1.0)

# 2. Kontext a architektura systému

## 2.1 Kontext systému

![kontextový diagram](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/Kontextovy_diagram.png)

## 2.2 Architektura systému, přehled podsystémů

![architektura systému](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/Architektura_systemu.png)

Systém dodržuje klasickou tří vrstvou architekturu. 

## 2.3 Zvolená technologie, programovací jazyk 

•	framework Qt 4 - přítomnost frameworku na Raspberry Pi 2 v stimulátoru  

•	C++ - vychází z volby použití frameworku Qt 4

# 3. Typy informací zpracovávané systémem

## 3.1 Vstupní a výstupní soubory

Vstupní a výstupní soubory jsou schémata nastavení jednotlivých testů. Formát těchto souborů je podle následujících xml souborů: 

•	[ERP schéma](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/erp_test.xml)

•	[BCI schéma](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/bci_test.xml)

•	[Response experiment schéma](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/re_test.xml)

## 3.2 Komunikace

Komunikace pro ERP experiment bude realizována podle následujícího [protokolu](https://github.com/neurofishteam/STDCR_monitor/blob/master/novy_protokol.pdf). Komunikace pro ostatní experimenty nebude implementována, pokud nebude dodán upravený protokol. 

Dále je pro komunikaci se stimulátorem přes sériový port využívána knihovna [qextserialport](http://qextserialport.github.io) ([licence](https://github.com/neurofishteam/STDCR_monitor/blob/master/3rdparty/qextserialport/LICENSE.md), [readme](https://github.com/neurofishteam/STDCR_monitor/blob/master/3rdparty/qextserialport/README.md)).

# 4. Návrh systému 

Vytvoření GUI a implementace přenosu parametrů. 

## 4.1 Přehled tříd

![Diagram tříd](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/uml_diagram.png)

## 4.1.1 MainWindow

Třída pro vytvoření okna aplikace a hlavního menu. 

**Konstruktor**

•	MainWindow(QWidget *parent) - konstruktor třídy MainWindow

**Destruktor**

•	~MainWindow() - destruktor třídy MainWindow

**Metody**

•	void initExperiments() - iniciuje instance experimentů, předá jim třídu stimulátor pro umožnění komunikace experimentů  


•	void menuButtonClick() - slot, přejde do zobrazení experimentu  

•	void backClick() - vrátí se z experimentu do hlavního menu 

•	void startStopClick() - předá experimentu příkaz k spuštění nebo zastavení experimentu 

## 4.1.2 Stimulator

Třída pro obsluhu sériové komunikace se stimulátorem. Obsahuje definice pro realizaci komunikačního protokolu.

**Konstruktor**

•	Stimulator(const QString filename = 0) - konstruktor třídy Stimulator, při jeho zavolání je možno nastavit seriové zařízení

**Metody**

•	void setFile(const QString filename) - nastaví název zařízení

•	void fileConnect() - připojí se k zařízení

•	void portDisconnect() - odpojí se od zařízení

•	bool isPortConnected() - vrací stav připojení zařízení

•	void sendMessage(char messageType) - obalí zprávu do paketu a odešle na zařízení

•	void incomingMessage(char, QByteArray) - signál, notifikuje připojené objekty a předá přijatý paket ze zařízení

•	void connected(bool) - signál, notifikuje připojené objekty o stavu připojení k zařízení
    
## 4.1.3 Experiment

Rozhraní pro společné vlastnosti experimentů. Poděděné vlastnosti se využívají pro jednotné ovládání experimentů z hlavního okna a naopak. Třída nelze instanciaovat.

**Metody**

•	virtual bool isImplemented() = 0 - povinný override, říká zda je experiment implementován, hodnota false vede k šedivému tlačítku v hlavním menu 

•	virtual QString getName() = 0 - povinný override, vrací název experimentu

•	virtual void setStimulator(Stimulator *port) - předá odkaz na třídu Stimulátor, při overridu je možné v experimentu například pověsit sloty na signály s příchozími informacemi    

•	virtual void changeExperimentState(bool state) - start a zastavení experimentu

•	void experimentStateChanged(bool) - signál, notifikuje o změně stavu, startu nebo zastavení experimentu

## 4.1.4 ERP

Třída experimentu Event-related potential.

## 4.1.5 BCI

Třída experimentu Brain–computer interface, obsahuje 3 experimenty C-VEP,F-VEP,T-VEP.

## 4.1.6 RESPONSE_EXPERIMENT

Třída experimentu RESPONSE_EXPERIMENT.

## 4.1.7 TEST_MODE

Třída experimentu TEST_MODE, slouží k otestování napětí simulátoru a funkčnosti jednotlivých led.

## 4.1.8 AUTOSTIMULATION

Třída experimentu AUTOSTIMULATION, neimplementováno.

## 4.1.9 BIOSENSOR_LOGGER

Třída experimentu BIOSENSOR_LOGGER, neimplementováno.

## 4.1.10 QSaveLoadWidget

Třída widgetu QSaveLoadWidget, jedná se o složěný widget pro výběr souboru ze seznamu popřípadě zadaní názvu, obsahuje tlačítka pro načtení a uložení souboru.

**Konstruktor**

•	QSaveLoadWidget(const QString directory, const QString prefix, const QString suffix, QWidget *parent = 0) - konstruktor třídy QSaveLoadWidget, nastavavíme adresář, prefix a suffix(koncovka) jména souboru

**Metody**

•	void refreshList() - slot, obnoví seznam souborů, například potom co experiment uloží soubor

•	void save(QString) - signál, notifikuje o vybrání souboru pro uložení

•	void load(QString) - signál, notifikuje o vybrání souboru pro načtení

## 4.1.11 QCheckGrid

Třída widgetu QCheckGrid, vytváří mřížku QCheckBoxů pro reprezentaci binárního pole, nebo čtvercové waveformy.

**Konstruktor**

•	QCheckGrid(int rows, int columns, QWidget *parent = 0) - konstruktor třídy QCheckGrid, nastavuje sloupce a řádky

**Metody**

•	void patternResize(int rows, int columns) - změní velikost mřížky, zvětšený prostor je naplněn nulami, zmenšený nenávratně ztracen 

•	std::vector<bool> value() - vrací binární pole

•	QString *toNiceString() - vrací pěkný řetězec jedniček a nul, odsazený každé 4 čísla

•	QString *toString() - vrací řetězec jedniček a nul

•	void fromString(QString s) - načte hodnotu z řetězce jedniček a nul

•	void valueChanged() - signál, notifikuje o změně hodnoty

## 4.1.12 QWaveForm

Třída widgetu QWaveForm, vykreslí vlnu čtvercového signálu.

**Konstruktor**

•	QWaveForm(int length, QWidget *parent = 0) - konstruktor třídy QWaveForm, nastavuje délku

**Metody**

•	QSize sizeHint() , QSize minimumSizeHint() - vrací velikost widget, obě stejně protože widget není roztažitelný
