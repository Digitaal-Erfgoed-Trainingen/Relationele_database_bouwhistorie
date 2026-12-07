---
title: "Ontwerp je eigen database"
teaching: 0 # teaching time in minutes
exercises: 10 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- Hoe pas ik wat ik nu weet over relationele databases toe op mijn eigen data?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Het geleerde kunnen toepassen op je eigen data

::::::::::::::::::::::::::::::::::::::::::::::::

In deze module heb je een goed idee gekregen van het relationeel datamodel en databases.
Nu is het zaak dit toe te passen op je eigen dataset. 

::: callout
## Geen eigen dataset?

Als je geen eigen dataset hebt om te gebruiken kun je gebruik maken van de dataset van alle archeologische vondsten die zijn gedaan bij de bouw van metro station `Rokin` voor de Amsterdamse Noord Zuid lijn.
Je kan deze dataset [hier downloaden](https://belowthesurface.amsterdam/nl/pagina/publicaties-en-datasets). Wanneer je deze data in een excel wilt inladen zal je dat via gegevens -> van tekst -> komms gescheiden en UTF-8 als encoding. Omdat dit behoorlijk lastis kan zijn hebben we [hier](https://github.com/Digitaal-Erfgoed-Trainingen/Relationele_database_bouwhistorie/raw/refs/heads/main/data/Below_the_surface_dataset.xlsx) ook een xlsx versie. In dit project is een relationele database platgeslagen tot een enkelvoudige tabel. Het is echter efficienter om het te publiceren als een relationele datanase. Aan jou de taak om hier een relationale database voor te ontwerpen. 
:::


::: challenge

## Ontwerp een database structuur voor je eigen dataset

Bekijk onderstaand *Entity Relation Diagram* (ERD) van de glas in gebouwen dataset die we tot nu toe hebben gebruikt.

```mermaid
erDiagram 
    accTitle: {Entity Relation Diagram historisch glas in gebouwen}
    direction LR

    GEBOUWEN ||--o{ GLASOBJECTEN : "bevat"

    GEBOUWEN {
        int gebouwid PK
        string Plaats
        string Straat
        string Huisnr
        string Provincie
        string Pand
        int Monumentnr
    }

    GLASOBJECTEN {
        int objectid PK
        int gebouwid FK
        string Datering
        string Circa_ja_nee
        string Soort_glas
        string Twijfel_ja_nee
        string Kleur
        string Details_01
        string Details_02
        string Product_Producent
        string Ontwerper
        string Plaatsing
        string Foto
    }
```
Gebruik voor deze opdracht je eigen dataset of de backup-dataset hierboven.

Denk na over de structuur van een relationele database voor jouw dataset. Als jouw data al in een database staat,
denk dan na over verbeteringen in de structuur op basis van wat je in deze module hebt geleerd.
Teken op een vel papier een diagram voor de structuur die je hebt bedacht. 
Je mag hiervoor de stijl van bovenstaand diagram gebruiken, maar voel je vrij om het anders te doen, zolang het voor jou duidelijk is.

:::: solution

Bespreek je diagram met een mede-cursist die ook al klaar is met deze oefening, of met de docent.
::::

:::

::::::::::::::::::::::::::::::::::::: keypoints 

- Er zijn meerdere manieren om je data vorm te geven. Een duidelijk model is curicaal!

::::::::::::::::::::::::::::::::::::::::::::::::
