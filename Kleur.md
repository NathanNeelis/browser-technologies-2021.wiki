# Kleur

Ik analyseer het begrip kleur als onderdeel voor progressive enhancement.
Tijdens deze analyse gebruik ik voorbeelden van mijn eigen portfolio website (nog wel in ontwikkeling). https://nathanneelis.github.io/portfolio2021/ 


## A11Y
In de WCAG richtlijnen voor kleur gaat het voornamelijk over het contrast.
Dit houd in wanneer een text goed leesbaar is en waneer niet. 
Deze richtlijnen geven je een goede indicatie wanneer een text voor iedereen goed leesbaar is, en wanneer mensen met een (tijdelijke) disability dit mogelijk niet kunnen lezen.

Kleur contrast kan je checken door een veelvuldig aanbod van contrast-checker programma's.
Ik gebruik hier zelf de website: https://contrast-ratio.com/ voor.

### Normal-sized tekst
De normale grootte van tekst op web is 1em oftewel 16px. Dit is in ieder geval wat je geleerd wordt tijdens de opleiding. Maar deze richtlijnen hanteren de grote van 14pt. En 1pt is 1.3333px. 
Volgens deze richtlijnen heeft normale tekst du een grootte van 18.5px.

De contrast richtlijn voor deze tekst is een ratio van 4.5:1.

### Large-sized tekst
Grote tekst is volgens de richtlijnen vanaf 18pt oftewel 24px.
Omdat deze tekst groter is de richtlijnen minder streng en hanteren we een contrast ratio van 3:1.

### Iconen:
Voor iconen geld de richtlijn om een contrast ratio van 3:1 aan te houden. Dezelfde ratio als voor grotere teksten.  

### Buttons:
Idem voor buttons geldt de ratio voor 3:1.  
Maar dit heeft wel wat haken en ogen. Want de contrast van de button moet 3:1 met de achtergrond zijn. Maar de tekst in de button, als deze kleiner is dan 24 px, wat in veel gevallen zo zou zijn denk ik moet deze wel een contrast houden van 4.5:1 met de kleur van de button.  

### Tekst over afbeeldingen:
Is deze tekst nog steeds leesbaar?  

### Custom tekst selection:
In css kan je de selection kleuren aanpassen, doe je dit, dan moet het contrast wel hoog genoeg blijven. Anders kan iemand niet lezen wat hij selecteert.  

### Example
In de afbeelding hieronder zie je het contact formulier op mijn portfolio website.
Leuk om deze eens te analyseren, want een beetje beschamend heb ik nog niet naar accessibility gekeken en ik weet nu al dat de contrast waardes niet voldoen. Maar laten we het eens analyseren!  

#### Kop: Say Hello  
Grootte: 22px   
Kleur tekst: Wit  
Kleur achtergrond: Aqua: #0ED2CB  
Contrast: 1.89!!  
Voldoet:  Nee totaal niet  
Improvement: Tekst vergroten naar 24px zodat je maar aan de 3:1 ratio hoeft te voldoen. En een andere achtergrond kleur kiezen waardoor je tekst wel goed te lezen is.   

#### Labels:
Grootte: 16px   
Kleur tekst: Wit  
Kleur achtergrond: Aqua: #0ED2CB  
Contrast: 1.89!!   
Voldoet:  Nee totaal niet  
Improvement: En een andere achtergrond kleur kiezen waardoor je tekst wel goed te lezen is en/of de tekst kleur aanpassen. Ook de grootte zou officieel naar 18.5px moeten.  

#### Button: 
Kleur button: Coral : #ff7f50  
Kleur achtergrond: Aqua: #0ED2CB  
Contrast met achtergrond: 1.32!!  
Voldoet:  Nee  

#### Button hover:
Kleur button: wit  
Kleur achtergrond: aqua  
contrast: 1.89  
Voldoet:  Nee   

#### Tekst button:
Grootte: 16px;  
Kleur tekst: Wit  
Kleur achtergrond: coral  
Contrast: 2.49  
Voldoet:  Nee  

#### improvements: 
Contrast ratio drastisch aanpassen. Deze kleuren zijn eigenlijk een slechte combinatie.
Ook zou de normale tekst van 16px naar 18.5px moeten geschaald worden en de kop van 22px naar 24px.
Maar de grootste issue is toch wel echt het contrast.  

<img width="1060" alt="Schermafbeelding 2021-03-11 om 13 06 01" src="https://user-images.githubusercontent.com/55492381/110790659-9b19b280-8271-11eb-9b74-8709ae751800.png">  
  
Bron: https://www.a11yproject.com/checklist/#color-contrast  
Bron: https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html  
  

## Kleurenblindheid
De meest voorkomende kleurenblindheid is een anomale trichromatopsie.
In deze vorm van kleurenblindheid is het zien van kleuren normaal, maar 1 van de fotopigmenten heeft een verschoven optimale gevoeligheid voor een bepaalde kleur. Hierdoor veranderd de kleuren waarneming. De leuteranomalie is de meestvoorkomende afwijking, dit geldt zowel voor mannen als vrouwen. Maar lieft 4.9% van de mannen heeft deze afwijking en 0.38% bij de vrouwen. Volgens de cijfers van kleurenblindheid.nl  
  
bron: https://www.kleurenblindheid.nl/kleuren/soorten.html  
  
Om mensen met kleurenblindheid een handje te helpen is er de extension 'Dalton' in de Chrome browser.  
In deze extension kan je kleur van de website aanpassen naar beter leesbaardere kleuren voor de gebruiker. Er zijn drie opties;  
* Deuteranomalie 
* Protoanomalie
* Tritanomalie
  
Door de optie te kiezen waarin de letters het slechts leesbaar zijn kan je aan de hand van de sliders voor kleur instelling en scherpte de kleuren zo aanpassen zodat ze beter leesbaar zijn voor jou.  

Hieronder weer het voorbeeld van het formulier van mijn portfolio website, maar dan met de kleuren aangepast met de Dalton extension op basis van een deuteranomalie afwijking.   
  
![kleurblindheid](https://user-images.githubusercontent.com/55492381/110791132-23985300-8272-11eb-88cc-eab48e808a3d.gif)  
  
Deze opties kan je ook zelf in je MacBook aanpassen, zodat het niet alleen op de website veranderd maar over alles. Dit kan je doen in het accessibility tab over beeldschermen.  
  
<img width="449" alt="Schermafbeelding 2021-03-11 om 13 52 02" src="https://user-images.githubusercontent.com/55492381/110797134-0dda5c00-8279-11eb-94ab-abe4a6227f78.png"> <img width="449" alt="Schermafbeelding 2021-03-11 om 13 31 06" src="https://user-images.githubusercontent.com/55492381/110797236-2a769400-8279-11eb-89fe-14fbb46c7d6c.png">  
  

## High contrast mode
Op je Mac kun je aangeven dat je alles liever ziet in een hoge contact mode.  
Als een gebruike dit op zijn Mac aangeeft kun je hier ook rekening mee houden op je website.  
  
-- Je kan net als dark-mode en andere functies specifieke styling mee geven om de kleur contrast specifiek voor deze groep gebruikers aan te passen.  

**Dit dacht ik, maar ik krijg die op een Mac niet werkend??**  

  
--- 
Om hier even snel een voorbeeld van te geven pak ik weer het formulier van mijn portfolio website.
Als iemand de high-contrast mode aan heeft staan veranderd ook het uiterlijk van het formulier. Een voorbeeld zie je hieronder.

  
bronnen:  
https://www.a11yproject.com/posts/2020-01-23-operating-system-and-browser-accessibility-display-modes/#toc_Increased-Contrast-Mode  
https://www.iculture.nl/tips/mac-visuele-beperking/#:~:text=wat%20contrast%20overblijft.-,Zonder%20kleuren%20differenti%C3%ABren,voor%20dezelfde%20bolletjes%20of%20icoontjes.  
https://developer.mozilla.org/en-US/docs/Web/CSS/@media/-ms-high-contrast  


