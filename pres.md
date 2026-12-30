---
title: Systemudviklingseksamen
author: David Olsen
date: \today
theme: Copenhagen
aspectratio: 169
lang: da
navigation: empty
---

# Agenda
::: nonincremental
1. Vores løsning: Lorebound
2. Forundersøgelse, metodevalg & planlægning
3. Produktkvalitet & Component-Level-Design
4. Kvalitetssikring af proces & kode
5. Refleksion & procesforbedring
:::
# Hvad er Lorebound?
+ Dungeons & Dragons
+ Et værktøj til at bygge og organisere verdener

# Hvad indeholder en kampagne?
:::::::::::::: {.columns align=center}
::: {.column width="40%"}
+ Verdener & artikler
+ Kort & karakterer
+ *(Indsæt evt. stikord her)*
:::
::: {.column width="60%"}
![Kampagneside](lorebound-vision.jpg){ height=70% }
:::
::::::::::::::

# Forundersøgelse, metodevalg & planlægning
![Scrum](lorebound-vision.jpg){ height=70%}

# Produktkvalitet & Component-Level-Design
+ Kompleksitet
+ Tomme pakker (DoD, Reviews)

# Kvalitetssikring af proces & kode (SCM, CI & Test)
::: nonincremental
+ CI (`workflow.yml`)
+ Miljøvariabler (`.env`)
+ `ArticleServiceTest`
+ `SecurityConfigTest`
+ `CampaignServiceTest`
:::

# CI Pipeline (`workflow.yml`) {.shrink}

```yaml
name: Java CI with Maven
on:
  push:
    branches: [ "main", "dev-branch" ]
  pull_request:
    branches: [ "main", "dev-branch" ]
jobs:
  run-ci-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'oracle'
          cache: maven
      - name: Build and Test with Maven
        run: mvn test -Dspring.profiles.active=default
```



# Refleksion & procesforbedring
+ Retrospective
+ Konkrete ændringsforslag

# Retrospective
+ Hvad gik godt?
+ Hvad kunne gøres bedre?

# Konkrete ændringsforslag
+ *(Tilføj 2–3 konkrete punkter)*

# Skitsering af komponenter
![Tavle skitse af vores frontend struktur](wireframe/wireframe-vision.jpg){ height=75% }
