# Welkom op de DIY Dutch Smart-Meter wiki !

Bij het Expertisecentrum Technische Innovatie (ETI) van Avans Hogeschool te Breda is een goedkoop en eenvoudig do-it-yourself (DIY) elektronica kit ontwikkeld waarmee een slimme energiemeter kan worden uitgelezen. Deze kit bestaat uit een eenvoudig printplaatje, een minicomputer en wat losse componenten. Het in elkaar solderen en thuis aansluiten op de slimme meter is relatief eenvoudig. 

Het idee is dat de informatie uit alle aangesloten slimme meters verzameld wordt. Deze informatie is openbaar en kan worden gebruikt in onderzoek en onderzoek. **Belangrijk om te vermelden is dat de verzamelde informatie heel moeilijk herleidbaar is tot personen en/of locaties, hierover later meer.**

Avans Hogeschool en ETI nodigen iedereen uit om mee te doen in dit experiment.

## Hoe werkt het?

Het printplaatje is niets anders dan een interface die aangesloten wordt op de datapoort van een slimme meter. Deze poort heet ook wel de P1 poort. De minicomputer op het printplaatje zet P1 poort informatie om naar een internetprotocol. Bij Avans Hogeschool wordt deze informatie in een database opgeslagen. De minicomputer is met het internet verbonden via de draadloze WiFi thuis.

Het printplaatje wordt gevoed met een standaard telefoonoplader. Het printplaatje wordt op de slimme meter aangesloten met een standaard (ouderwetse) vaste-telefoon-kabeltje. 

De informatie uit de P1 poort bevat informatie over het elektriciteit- en (meestal) aardgasverbruik. Oudere meters verversen deze infomatie elke 10 seconden, recentere meters elke seconde. Het printplaatje beperkt dit tot 1 bericht per 30 seconden. Per dag wordt ongeveer 2.5 Mbyte aan data verstuurd, dit is te vergelijken met een lage resolutie foto of een mp3 song.

#Welke informatie wordt verzonden


