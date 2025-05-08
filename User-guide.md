# Oppsett og tilrettelegging av QGIS for NiN naturtypekartlegging

## Innhold
- [1 Oppsett og tilrettelegging](#oppsett-og-tilrettelegging)
  - [1.1 Installer Plugin](#installer-plugin)
  - [Opprett prosjekt](#opprett-prosjekt)
  - [Tilpass prosjekt](#tilpass-prosjekt)
  - [Eksportere prosjekt til QField](#eksportere-prosjekt-til-qfield)
- [2 Kartlegging](#kartlegging)
- [3 Feilsøking](#feilsøking)

## 1 Oppsett og tilrettelegging

Åpne QGIS (versjon 3.34 eller nyere)


### 1.1 Installer Plugin (avhengig av internett-tilkobling)

#### 1.1.1 Gå til Plugins i Menu Toolbar og klikk på Manage and Install Plugins...

#### 1.1.2 Søk etter "Natur i Norge kartlegging" i søkefeltet. Klikk på "Natur i Norge kartlegging". Klikk på Install Plugin

Du vil nå se ikonet for "Natur i Norge"-kartlegging i verktøymenyen.


### 1.2 Opprett prosjekt

#### 1.2.1 Klikk på ikonet for "Natur i Norge"-kartlegging
Det vil dukke opp et vindu med flere valgmuligheter.

#### 1.2.2 Velg kategorier som skal være tilgjengelige under kartleggingen
Et prosjekt kan kun inneholde ett typesystem, men det er mulig å velge flere hovedtypegrupper fra samme typesystem. Et prosjekt kan kun inneholde kategorier fra én kartleggingsmålestokk.

##### 1.2.2.1 Klikk på nedtrekksmenyen for å velge typesystem
##### 1.2.2.2 Huk av boks(er) for å velge hovedtypegruppe(r)
##### 1.2.2.3 Klikk på nedtrekksmenyen for å velge kartleggingsmålestokk

#### 1.2.3 Huk av én av boksene for å velge koordinatsystem
Projeksjon av tredimensjonale data på todimensjonale flater vil alltid medføre forvrengninger. Graden av forvrengning varierer mellom ulike områder, avhengig av hvilket koordinatsystem som benyttes. Derfor bør koordinatsystemet velges ut fra hvor kartleggingen skal foregå.

#### 1.2.4 Velg hvor prosjektet skal lagres
##### 1.2.4.1 Klikk på ... 
##### 1.2.4.2 Naviger til mappen hvor du ønsker at prosjektet skal lagres
##### 1.2.4.3 Trykk på feltet File name:
##### 1.2.4.4 Skriv inn filnavnet du ønsker at prosjektet skal ha
##### 1.2.4.5 Klikk på Save

#### 1.2.5 Velg ev. WMS/WMTS-lag
Topografiske kart og flybilder er viktige hjelpemidler under kartlegging. Her kan du velge hvilke(t) kartlag som skal importeres til prosjektet.

#### 1.2.6 Lukk vinduet

### 1.3 Tilpass prosjekt

1.3.1 Legg til egne kartlag

1.3.2 Legg til raster

1.3.3 Legg til vektor

### 1.4 Eksportere prosjekt

## 2 Kartlegging

### 2.1 Importere prosjekt (QField)
Slå på GPS
Begynn å kartlegge
Registreringsskjemaet
Digitalisering av polygoner
Registrering av kartleggingsenheter

## 3 Feilsøking

Topologifeil

## Eksportere prosjekt til QGIS