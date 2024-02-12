# profile card in node (1)
Ik heb mijn visitekaartje getest door:
* in de terminal van mijn visitekaartje ```npm start``` in te toetsen. Hiermee start ik de server op en kan ik de url openen in mijn browser via de server http://localhost:8000/.
* het werkt, ik sluit de terminal weer door ```^c``` in te toetsen.


# profile card with REST API and JSON (2)

## html validator

<img width="822" alt="image" src="https://github.com/wingsvn/connect-your-tribe-profile-card/assets/144009709/b1400b06-af39-4707-a1c0-78c53d89a931">

oplossing: een ander element gebruiken ipv ```<section>```, bijv een ```<div>```

## lighthouse test

<img width="837" alt="image" src="https://github.com/wingsvn/connect-your-tribe-profile-card/assets/144009709/9673a7b5-d95c-4610-9422-48866f59c279">

Voor de interactie heb ik ```:has()``` gebruikt, deze werkt wel op google, maar niet op safari. 
