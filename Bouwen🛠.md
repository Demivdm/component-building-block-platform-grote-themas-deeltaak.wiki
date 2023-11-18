# Bouwen

Met bouwen ben ik begonnen met progressive enhancement door te beginnen met platte html en de functies.

## Progressive enhancement

Ik ben begonnen met de header en footer van het andere project erin te zetten. Vervolgens heb ik alle benodigde html toegevoegd en dat zag er ongeveer zo uit.

![pgt-first-layer](https://github.com/Demivdm/component-building-block-platform-grote-themas-deeltaak/assets/112861166/cbb19063-8525-4118-bb25-eaf9dd808987)

Vervolgens heb ik alleen de functionaliteit toegevoegd,hieronder is het mobiele menu gesloten.

![image](https://github.com/Demivdm/component-building-block-platform-grote-themas-deeltaak/assets/112861166/6bc97df2-3afa-4473-bbe4-bc5036f8cb9c)

Het menu na het open klikken op mobiel

![image](https://github.com/Demivdm/component-building-block-platform-grote-themas-deeltaak/assets/112861166/2a092c42-41f3-4808-a98a-7261a4a940ca)

Het volledig opgeklapte menu

![image](https://github.com/Demivdm/component-building-block-platform-grote-themas-deeltaak/assets/112861166/3eedf76b-1b2f-4c23-81af-1e7895ed099d)

## Responsive

Om het component optimaal repsonsive te maken ben ik begonnen het maken van een mobiel menu. Vanaf daar heb ik het scherm groter gemaakt en de breakpoints opgezocht. Daarna heb ik media queries gemaakt.

```css
 @media (min-width: 700px) {
    .mobile-menu-dropdown {
      display: flex;
      flex-direction: column;
    }
    .nav-bar > button {
      display: none;
    }
  }

```

## Toegankelijk

Voor toegankelijkheid ben ik begonnen met het semantisch maken van de html. Verder heb ik een focus state toegevoegd aan de menu items.

```css

.mobile-menu-dropdown *:focus {
  
    outline: 2px solid aqua; 
    background-color: aqua;
    color: black;
  }
```

## Performance

### onMount

Tijdens de code review op vrijdag 17 november kreeg ik de vraag waarom ik geen onmount gebruik, in vorige projecten heb ik dit wel gebruikt maar in dit project niet. Ik vroeg me af of Onmount effect zou hebben op de performance van het component. Ik heb aan chatgpt gevraagd wat onMount precies kan doen voor het component. 

onMount heeft het meeste effect wanneer je aanpassingen aan de DOM doet, asynchrone functies hebt, of wanneer je data ophaalt. Omdat ik door het menu te openen en te sluiten, classes toggle doe ik aanpassingen aan de DOM. Maar sinds het menu update(opent en sluit) op basis van klik, en niet perse wanneer het component wordt gemount, heb ik ervoor gekozen om in dit geval geen onMount te gebruiken.

Hieronder nog een quote van Chatgpt die uitlegt waarom ik de onMount functie niet perse nodig heb.
> "Using the onMount lifecycle function itself may not directly impact the performance of opening and closing a menu, as onMount is primarily designed for actions that need to occur once when a component is first mounted. It's not specifically designed for handling ongoing dynamic changes or updates to the DOM based on user interactions or other events."


