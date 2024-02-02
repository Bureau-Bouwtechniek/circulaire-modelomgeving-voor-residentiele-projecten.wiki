# Intro
Het ‘circulaire modelomgeving voor residentiële projecten’ [CMRP] -project onderzoekt de mogelijkheden om tijdens het ontwerpproces reeds gefundeerde circulaire keuzes te kunnen maken.

Hierbij willen we, op basis van de modellen die ontwikkeld worden tijdens de ontwerpfase van een gebouw, inzichten geven aan de ontwerper, bouwheer en/of koper over de circulariteit van het project. Door de verschillende partijen te informeren trachten we hen te sturen in het toepassen van circulaire ontwerpkeuzes. Hoe vroeger in het proces circulaire keuzes kunnen gemaakt worden, hoe makkelijker deze kunnen worden toegepast.

# Installatie
### Pyrevit 
Download en instaleer Pyrevit: [Pyrevit releases](https://github.com/eirannejad/pyRevit/releases)
### CMRP
1. Download de laatste release van de CMRP-toolset op Github: [CMRP releases](https://github.com/Bureau-Bouwtechniek/circulaire-modelomgeving-voor-residentiele-projecten/releases)
2. Kopieer de `CMRP.extension` folder naar: `C:\Users\%USERNAME%\AppData\Roaming\pyRevit\Extensions`

# CMRP-Project opstarten
Voor de opstart van een nieuw project dienen volgende stappen gevolgd te worden:
1. Start een nieuw Revit-project met de meegeleverde [CMRP-template](https://github.com/Bureau-Bouwtechniek/circulaire-modelomgeving-voor-residentiele-projecten/blob/429e462fd6384afb9de83de4c8c670c8e78dd78d/CMRP_Template.rte)
2. Bij `Manage > Manage Links` selecteer het CMRP-Linkedproject en gebruik **Reload From** om het te analyseren model in te laden.
3. Vul ook de Projectname en Projectnumber in bij `Manage > Projectinformation`.
4. Hierna kan alle informatie voor het CMRP-project worden ingevuld onder: `CMRP > Settings`
5. Finaal importeer je de gewenste levels & grids via `CMRP > Levels/Grids`

Je kan nu elke analyse apart laten lopen of ze alle tezamen door de knop 'All' te gebruiken.