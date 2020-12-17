# Cíl aplikace
Aplikace slouží k zobrazování informací o vesmírných tělesech v blízkosti Země. 
# Návrh aplikace
Aplikace bude rozdělena do dvou formulářů. Prvním bude hlavní stránka, která bude fungovat jako list zobrazených těles. Druhý formulář bude představovat stránka "Detail tělesa", na které se budou zobrazovat rozšířené informace o tělesu. 

## Přehled těles (hlavní stránka)
Hlavní stránku budou obsahovat jednotlivé tělesa a pole s informací o času poslední aktualizace. Tělesa se budou řadit podle data přiblížení k Zemi. Nejnovější položky budou nahoře.
Každá položka tělesa bude obsahovat:
1. Jméno tělesa
1. Datum přiblížení
1. Rychlost tělesa (v km/s)
1. Odhadovaný průměr tělesa (v m)
1. Tlačítko pro přesun na stránku s podrobnostmi

![Hlavní stránka](https://github.com/ASkarvada/Asteroidy/blob/master/1.PNG)

## Detail tělesa
Stránka obsahuje informace o rozkliklém tělesu.
Zobrazené detailní informace:
1. Jméno tělesa
1. Datum přiblížení
1. Rychlost
   * v km/s
   * v km/h
1. Odhadovaný průměr
   * v metrech
   * v kilometrech
1. Vzdálenost od země
   * v kilometrech
   * v astronomických jednotkách
   * v lunárních jednotkách

![Stránka s podrobnostmi](https://github.com/ASkarvada/Asteroidy/blob/master/2.PNG)



# Technický popis

## Prostředí a programovací jazyk
Aplikace bude programována v jazycek C#, konkrétně pomocí Xamarin Forms.

## Uživatelské role
V aplikace bude existovat pouze jedna role. Role "čtenáře" zobrazovaných informací o tělesech.

## Zobrazovaná data
Data budou získány pomocí API ze stránek společnosti NASA:
> https://api.nasa.gov/

Jedná se o API přesně nazvanou **Neo - Feed** ze skupiny **Asteroids - NeoWs**
> GET https://api.nasa.gov/neo/rest/v1/feed?start_date=START_DATE&end_date=END_DATE&api_key=API_KEY

Příklad zobrazovaných dat:
> https://api.nasa.gov/neo/rest/v1/feed?start_date=2015-09-07&end_date=2015-09-08&api_key=DEMO_KEY 

## Způsob aktualizace
Aktualizace se bude provádět každých 5 minut, pokud bude zařízení připojené k internetu. V případě nedostupnosti internetového připojení se zobrazí poslední aktualizovaná data.