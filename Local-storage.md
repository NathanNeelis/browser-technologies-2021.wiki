# Local storage

**Ik analyseer het begrip local storage als onderdeel voor progressive enhancement.**  
**Tijdens deze analyse gebruik ik voorbeelden van mijn eigen portfolio website (nog wel in ontwikkeling).**  
**https://nathanneelis.github.io/portfolio2021/**

## Local storage
Local storage is een file waarin je kleine hoeveelheden data kan opslaan per gebruiker.  
Deze data blijft bestaan wanneer je de pagina afsluit of refreshed.  

### Waarvoor kan je dit gebruiken?
Je kan dit bijvoorbeeld gebruiken om data uit een formulier op te slaan dat de gebruiker invult.  
In mijn portfolio website sla ik de naam en email op van degene die mij een bericht stuurt.   
Zo, als hij volgende keer op de website komt, staan deze gegevens alvast vooraf ingevuld.    
  
<img width="1420" alt="Schermafbeelding 2021-03-11 om 14 34 27" src="https://user-images.githubusercontent.com/55492381/110795223-e4b8cc00-8276-11eb-8b7d-fc543900a8eb.png">  
  
Youtube gebruikt de local storage bijvoorbeeld om je volume te onthouden.  
Zie voorbeeld hieronder.   
  
<img width="437" alt="Schermafbeelding 2021-03-11 om 15 25 47" src="https://user-images.githubusercontent.com/55492381/110802188-3e70c480-827e-11eb-9c2b-276597c46ab9.png">
  
### Ondersteuning
Tegenwoordig wordt local storage overal wel ondersteund. In de afbeelding hieronder van caniuse.com zie je dat er enkele oude browsers zijn die dit niet ondersteunen. De trick zit hem meer in of mensen de localstorage hebben uitgezet of niet. Hieronder daar meer over.  
  
<img width="1317" alt="Schermafbeelding 2021-03-11 om 14 42 56" src="https://user-images.githubusercontent.com/55492381/110796282-14b49f00-8278-11eb-808f-c237457aaf55.png">

### Kan je de local storage uitzetten?
Ja dat kan! Bijvoorbeeld in Chrome kan je dit uit te zetten door in je privacy instellingen alle cookies te blokkeren. Deze instelling houdt ook in dat je local storage disabled wordt.

<img width="400" alt="Schermafbeelding 2021-03-11 om 14 36 25" src="https://user-images.githubusercontent.com/55492381/110795469-2ba6c180-8277-11eb-8434-fe312b31ffbf.png">

### Wat houdt dit in voor websites die dit wel gebruiken?
Ik ben dit eens gaan testen in mijn portfolio website.  
Ik heb mijn cookies volledig disabled en ben mijn formulier gaan invullen en versturen.  
Wat mij direct opvalt is dat formulier nog wel werkt, maar de javascript die ik geschreven heb om niet mijn pagina te redirecten en een message te weergeven dat het bericht verstuurd is niet meer werkt. En dit komt omdat in mijn code, ik de local storage items opvraag en deze als input in mijn formulier wil zetten. Dit gaat nu niet, omdat dit disabled is en hierdoor werkt mijn javascript niet meer. Sterker nog, de rest van mijn javascript werkt nu ook niet meer. 
  
<img width="464" alt="Schermafbeelding 2021-03-11 om 14 21 01" src="https://user-images.githubusercontent.com/55492381/110794965-94da0500-8276-11eb-83ef-9803407539ca.png">  

### Oplossing
Wat ik hiervoor zou kunnen doen is het opsplitsen van mijn functies in meerdere javascript files.  
Maar je kan ook checken of de local storage beschikbaar is. Als dit zo is, voer je functies uit, zo niet voer ze niet uit. Dan breek je de rest van je javascript niet.  
  
Je kan dit bijvoorbeeld checken door de volgende code:

```javascript
function lsTest(){
    var test = 'test';
    try {
        localStorage.setItem(test, test);
        localStorage.removeItem(test);
        return true;
    } catch(e) {
        return false;
    }
}

if(lsTest() === true){
    // available
}else{
    // unavailable
}
```


Bron: https://stackoverflow.com/questions/16427636/check-if-localstorage-is-available  
Bron: https://superuser.com/questions/298922/chrome-chromium-disable-html5-localstorage-and-databases-for-all-webpages-or  
Bron: https://caniuse.com/?search=localstorage  

