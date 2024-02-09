# profile card with node (1)
Ik heb mijn oude visitekaartje overgezet naar Node door:
* mijn css bestanden en images te kopiëren naar de ```/public```map in mijn nieuwe repository "connect-your-tribe-profile-card". 
* in html link ik naar deze bestanden door te verwijzen naar ```/style/style.css``` en ```images/name123.png```
* ik heb vervolgens mijn html code van mijn oude visitekaartje uit elkaar gehaald en in 3 delen/bestanden opgesplitst. Deze heb ik in dit nieuwe project verdeeld over ```/views/partials/head.ejs```, ```/views/index.ejs``` en ```/views/partials/foot.ejs```. Door het gebruik van ```/views/partials/head.ejs``` en ```/views/partials/foot.ejs```hoef ik mijn code niet te herhalen.
* in ```/views/index.ejs``` laat ik de regels  ```<%- include('./partials/head') %>``` en ```<%- include('./partials/foot') %>``` staan. Dit geeft namelijk aan dat de inhoud van deze bestanden meegenomen moeten worden.