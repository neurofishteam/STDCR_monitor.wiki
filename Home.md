# 1.	Úvod

## 1.1	Předmět specifikace

Cílem projektu je navrhnout a implementovat aplikaci pro linux, která bude umožňovat do grafického rozhraní zadávat parametry a ovládat stimulátor pro neuroinformatické experimenty vytvořený na KIV. Komunikace se stimulátorem bude vedena přes Bluetooth, případně přes sériový port. Aplikace bude umožňovat zadávání parametrů stimulace, ovládání stimulátoru (spuštění a zastavení stimulace) a zobrazení výsledků některých experimentů (reakční doba měřené osoby).

Stimulátor je používán pro psychologický výzkum a klinickou diagnostiku. Je vybaven generátorem signálů pro synchronizaci s počítačem, na kterém jsou zaznamenávány vyšetřované mozkové aktivity.

## 1.2	Cílové publikum, návod ke čtení

Specifikace slouží k popisu celého produktu. Primárně slouží jako dohoda mezi zadavatelem Ing. Pavlem Mautnerem, Ph.D. a týmem. Další osobou, které je tento dokument určen, je přednášející a cvičící předmětu KIV/ZSWI Ing. Roman Mouček, Ph.D.

## 1.3	Rozsah projektu

Naším úkolem je vytvořit grafické rozhraní v linuxu pro ovládání stimulátoru. Definovat a implementovat přenos parametrů mezi aplikací a stimulátorem přes sériové rozhraní a Bluetooth.

## 1.4	Odkazy

•	hardware stimulator - [neuroinformatics.kiv.zcu.cz](http://neuroinformatics.kiv.zcu.cz/articles/read/hardware-stimulator-for-cognitive-research_2015-01-15)

•	Raspberry Pi 2 - [raspberrypi.org](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)

•	Qt 4 knihovna - [qt.io](http://www.qt.io/)


# 2.	Obecný popis

## 2.1	Kontext systému

Cílem aplikace je nahradit dotykový displej umístěný na stimulátoru. Aplikace bude umožňovat snadné a přehledné zadávání parametrů pro stimulátor.

![vztahy systému](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/obrazek_2.1.png)

## 2.2	Funkce produktu

•	snadné a přehledné ovládání stimulátoru, 

•	komunikace stimulátoru s počítačem Raspberry Pi 2. 

## 2.3	Třídy uživatelů

•	LAIK - osoba, jež nemusí zcela rozumět problematice, ale z aplikace pochopí a zaznamená výsledky.

•	ODBORNÍK - osoba, která rozumí problematice a využije zaznamenaných dat, případně data pomocí aplikace pouze zaznamená.

•	PACIENT - osoba, která je vystavena testům stimulátoru. Může sledovat výsledky testů.

## 2.4	Provozní prostředí

Aplikace bude provozována na počítači Raspberry Pi 2 s linuxovým systémem. Parametry hardwaru jsou následující: procesor ARM Broadcom BCM2836 (0.9 GHz) a 1 GB RAM.
Na počítači je vyžadována přítomnost Bluetooth modulu a podpora frameworku Qt 4. 
Aplikace je primárně vyvíjena pro potřeby výzkumu na NTIS v Plzni a následně pro lékařské pracovníky. 

## 2.5	Omezení návrhu a implementace

Aplikace musí být psána v jazyce C++ s knihovnou Qt 4. Přenos parametrů je určen protokolem pro stimulátor. 

## 2.6	Uživatelská dokumentace 

Uživatelská dokumentace bude obsahovat návod k ovládání programu. 

## 2.7	Předpoklady a závislosti

Aplikace by měla být nezávislá na operačním systému, vyžadována je pouze přítomnost Qt 4 frameworku, ale primárně je vyvíjena pro linuxový operační systém. 

# 3.	Funkce systému

## 3.1	Nastavení parametrů stimulátoru

### 3.1.1	Popis a priorita

Nastaví parametry stimulátoru přes rozhraní Bluetooth nebo sériový port. Parametry budou zadávány do GUI aplikace. Priorita vysoká. 

###  3.1.2	Události a odpovědi

Tato funkce bude reagovat na požadavek z aplikace pro přenos parametrů. 

###  3.1.3	Funkční požadavky

•	POŽADAVEK-1: komunikace pomocí Bluetooth 
	
•	POŽADAVEK-2: komunikace pomocí sériového portu 

•	POŽADAVEK-3: GUI aplikace

## 3.2	Uložení naměřených dat

### 3.2.1	Popis a priorita

Funkce bude ukládat naměřená data do souboru. Priorita střední.

### 3.2.2	Události a odpovědi

Aplikace uživateli umožní uložení přijatých dat do libovolného textového souboru. 

### 3.2.3	Funkční požadavky

•	POŽADAVEK-1: uložení získaných dat
	
•	POŽADAVEK-2: formát uložených dat umožní jejich další zpracování 

## 3.3	Uložení a načtení schémat nastavení stimulátoru 

### 3.3.1	Popis a priorita

Funkce umožní uložit, případně načíst nastavení stimulátoru pro jednotlivé testy. Priorita střední.

### 3.3.2	Události a odpovědi

Aplikace uživateli umožní uložení, případně načtení nastavení stimulátoru pro jednotlivé testy.
	
### 3.3.3	Funkční požadavky

•	POŽADAVEK-1: uložení nastavení 	

•	POŽADAVEK-2: načtení nastavení   