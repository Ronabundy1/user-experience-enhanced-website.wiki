# Analyseren
## Verslag van Leeractiviteit: Verbeteren van Websiteprestaties

Vandaag hebben we geleerd hoe we onze websites sneller en responsiever kunnen maken. Hier zijn een paar dingen die ik heb gedaan:

### Afbeeldingen die zich aanpassen aan verschillende schermen

Ik heb ervoor gezorgd dat de grote afbeelding op mijn startpagina er goed uitziet, of je nu op een computer, tablet of telefoon kijkt. Hierdoor laden de afbeeldingen sneller en past de pagina zich beter aan verschillende schermformaten aan.

### =Kleine bestanden gebruiken voor snellere laadtijden

Ik heb mijn afbeeldingen kleiner gemaakt zonder de kwaliteit te verliezen. Hierdoor laden mijn webpagina's sneller, vooral op mobiele apparaten.

###  Afbeeldingen slim laden

Ik heb een trucje toegepast waardoor afbeeldingen pas geladen worden als je naar beneden scrolt en ze bijna in beeld komen. Dit bespaart tijd bij het laden van de pagina.


```html
<img loading="lazy" 
```

<img width="1120" alt="image" src="https://github.com/Ronabundy1/user-experience-enhanced-website/assets/118179932/957ca895-cdf5-419c-8433-bbfeac4fe515">




### toevoegen van <picture>
later heb ik begrepen dat ```<picture>``` vooral handig kan zijn bij het toevoegen van verschillende versie van een afbeelding



```html
<!-- WebP bron voor browsers die WebP ondersteunen -->
<source srcset="/images/image.webp" type="image/webp">

<!-- Fallback voor browsers die WebP niet ondersteunen -->
<source srcset="/images/image.jpg" type="image/jpeg">

<!-- Fallback als geen van de bronnen wordt ondersteund -->
<img src="/images/image.jpg" alt="Logo Dienstenmarkt Markt Amsterdam" 
     loading="lazy" width="600" height="340" style="max-width: 100%; height: auto;">
```

# **Ontwerpen**'


![6a47388c-7e68-41c7-bbe3-cf73decba837](https://github.com/Ronabundy1/user-experience-enhanced-website/assets/118179932/521231ce-4c2c-46c0-9c34-495cf568b851)

![210f9996-2456-4beb-88b3-8a3198779b04](https://github.com/Ronabundy1/user-experience-enhanced-website/assets/118179932/c29abe09-14ad-46f3-8ac0-ac64f23bf091)

# Bouwen
* **Like Button** : https://github.com/Ronabundy1/user-experience-enhanced-website/blob/ad32e751c4f0c58829c47567fe58f4e0c99a7d24/app.js#L96C1-L142C1
* **Javascript** : https://github.com/Ronabundy1/user-experience-enhanced-website/blob/ad32e751c4f0c58829c47567fe58f4e0c99a7d24/public/main.js#L1C1-L39C2

een minpunt van mij om was voor de like button het beter was om hiervan een formulier van te maken zodat het mogelijk werkt als js uit staat 

# Testen

### **/Post Likebutton**

https://rich-lime-raven.cyclic.app/vraagenaanbod

Mijn post Werkt bijna, ik moet alleen alle Ui states werkend krijgen voor de gebruiker 

### Break-the-Web

ik Heb deze week als opdracht mijn eigen website getest
en kwam uit de volgende resultaten:

**Homepage (desktop)**
<img width="426" alt="Break the web eigen site" src="https://github.com/Ronabundy1/user-experience-enhanced-website/assets/118179932/d6ce76c1-90e8-4bc4-9224-efd4c34258a4">

**Vraagaanbod(Desktop)**

<img width="432" alt="vraagaanbod breakweb" src="https://github.com/Ronabundy1/user-experience-enhanced-website/assets/118179932/8d5656eb-1726-4b5d-96d7-bda5efa812ee">

Natuurlijk uit de de opdracht van woensdag blijkt dat afbeeldingen niet de juiste formaat hebben en wat kwam er uit 

<img width="423" alt="Schermafbeelding 2024-04-26 110039 vraagaanbod image" src="https://github.com/Ronabundy1/user-experience-enhanced-website/assets/118179932/ab4d07aa-4c35-4995-83b8-010b2cc25166">

**Bronnen**

[Responsive images](https://icthva.sharepoint.com/:b:/r/sites/FDMCI_EDU_CMD_FDND_2324/Gedeelde%20documenten/Sprint%2010%20-%20User%20Experience/S10W2-02-Responsive-Images.pdf?csf=1&web=1&e=9CeU70)

[Lazy loading](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading)


