# 1.	Úvod

## 1.1	Předmět specifikace

Cílem projektu je navrhnout a implementovat aplikaci pro linux, která bude umožňovat do grafického rozhraní zadávat parametry a ovládat stimulátor pro neuroinformatické experimenty vytvořený na KIV. Komunikace se stimulátorem bude vedena přes Bluetooth, případně přes sériový port. Aplikace bude umožňovat zadávání parametrů stimulace, ovládání stimulátoru (spuštění a zastavení stimulace) a zobrazení výsledků některých experimentů (reakční doba měřené osoby).

## 1.2	Cílové publikum, návod ke čtení

Specifikace slouží k popisu celého projektu. Primárně slouží jako dohoda mezi zadavatelem Ing. Pavlem Mautnerem, Ph.D. a týmem. Další osobou, které je tento dokument určen, je přednášející a cvičící předmětu KIV/ZSWI Ing. Roman Mouček, Ph.D.

## 1.3	Rozsah projektu

Naším úkolem je vytvořit grafické rozhraní v linuxu pro ovládání stimulátoru. Vytvořit přenos parametrů mezi aplikací a stimulátorem přes sériové rozhraní a Bluetooth.

## 1.4	Odkazy

•	hardware stimulator - neuroinformatics.kiv.zcu.cz

•	Raspberry pi 2 - raspberrypi.org

•	Qt4 knihovna - qt.io


# 2.	Obecný popis

## 2.1	Kontext systému

Cílem aplikace je nahradit dotykový displej umístěný na stimulátoru. Aplikace bude umožňovat snadné a přehledné zadávání parametrů pro stimulátor.

![vztahy systému](https://github.com/neurofishteam/STDCR_monitor/blob/specifikace/obrazek_2.1.png)

## 2.2	Funkce produktu

•	snadné a přehledné ovládání stimulátoru, 

•	komunikace stimulátoru s počítačem Raspberry pi 2. +diagram datový toků, případů užití, diagram tříd

## 2.3	Třídy uživatelů

•	LAIK - osoba, jež nemusí zcela rozumět problematice, ale z aplikace pochopí a zaznamená výsledky.

•	ODBORNÍK - osoba, která rozumí problematice a využije zaznamenaných dat, případně data pomocí aplikace pouze zaznamená.

•	PACIENT - osoba, která je vystavena testům stimulátoru. Může sledovat výsledky testů.
