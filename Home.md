# Welkom op de DIY Dutch Smart-Meter wiki !

Bij het Lectoraat Smart Energy van het Center of Expertise MNEXT is een goedkope en makkelijk in elkaar te zetten do-it-yourself (DIY) kit(je) ontwikkeld waarmee de slimme energiemeter thuis kan worden uitgelezen. Het kitje bestaat uit een printplaat, een minicomputer en wat losse elektronica componenten. Het in elkaar solderen, configureren en thuis aansluiten op de slimme meter is een eenvoudige klus.

Het doel van dit alles is informatie uit veel aangesloten slimme meters te verzamelen. Deze informatie kan dan worden gebruikt in onderzoek en onderwijs. **Alle opgeslagen informatie is niet herleidbaar tot personen en/of locaties, hierover later meer**. Alle verzamelde informatie is openbaar.

Avans Hogeschool en het lectoraat Smart Energy nodigen iedereen uit om mee te doen in dit experiment. Voor de [bouwhandleiding](https://github.com/AvansETI/SmartMeter_DIY/wiki/3.-Bouwhandleiding-(hardware-v2.1)) klik [hier](https://github.com/AvansETI/SmartMeter_DIY/wiki/3.-Bouwhandleiding-(hardware-v2.1)).

## Hoe werkt het?

Het printplaatje is niets anders dan een interface die aangesloten wordt op de datapoort van een slimme meter. Deze poort heet ook wel de P1 poort. De minicomputer op het printplaatje zet P1 poort informatie om naar een internetprotocol. Bij Avans Hogeschool wordt deze informatie in een database opgeslagen. De minicomputer is met het internet verbonden via de draadloze WiFi thuis.

Het printplaatje wordt gevoed met een standaard telefoonoplader. Het printplaatje wordt op de slimme meter aangesloten met een standaard (ouderwetse) vaste-telefoon-kabeltje. 

De informatie uit de P1 poort bevat informatie over het elektriciteit- en (meestal) aardgasverbruik. Oudere meters verversen deze infomatie elke 10 seconden, recentere meters elke seconde. Het printplaatje beperkt dit tot 1 bericht per 30 seconden. Per dag wordt ongeveer 2.5 Mbyte aan data verstuurd, dit is te vergelijken met een lage resolutie foto of een mp3 song.

## Welke informatie wordt verzonden

Elke minicomputer heeft een unieke code (Avans noemt dit _signature_), Avans kan en wil deze code niet weten! Met behulp van deze code kun je je eigen gegevens opvragen, iemand die deze code kan herleiden naar jou als persoon kan dus jouw gegevens opvragen en hier informatie uit afleiden waardoor je privacy mogelijk in gevaar komt. De informatie uit jouw slimme meter is van jou maar door deze te delen kunnen studenten en onderzoekers aan slimme toepassingen werken. De informatie uit de slimme meter wordt samengevoegd met het unieke nummer en verstuurd naar de Avans database. De verzonden informatie ziet er als volgt uit:

`{`
	`"datagram": {`
		`"p1": "/XMX5LGBBFG1012471273\r\n......0S)(03756.881*m3)\r\n!05FD\r\n",`
		`"s1": {`
			`"unit": "W",`
			`"value": 0`
		`},`
		`"signature": "00000000d926eb43",`
		`"s0": {`
			`"unit": "W",`
			`"value": 0`
		`}`
	`}`
`}`

