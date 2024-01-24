# 1. Analyseren🔎

## Teamcanvas
<img width="654" alt="Scherm­afbeelding 2024-01-08 om 19 39 37" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112857444/78ed1ff3-ee40-42e0-ab59-7bd1aa606e6e">

# 2. Ontwerp🎨

Atomic design is een ontwerpmethodologie die de organisatie van componenten in een hiërarchie benadrukt. Het bestaat uit atomen (individuele UI-elementen), moleculen (combinaties van atomen met specifieke functionaliteiten), en organismen (complexere componenten gevormd door atomen en moleculen). 

## Atomic Desgin🎨

<img width="337" alt="Schermafbeelding 2024-01-11 om 21 52 02" src="https://github.com/zenitba/FDND-FinalSpatwater/assets/112856019/cad3112d-589f-4640-8de4-7204a2adf14b">

**Bronnen**

>https://atomicdesign.bradfrost.com/chapter-2/

**Mappenstructuur**

<img width="170" alt="Schermafbeelding 2024-01-17 om 15 23 58" src="https://github.com/zenitba/FDND-FinalSpatwater/assets/112856019/c332d2fb-753f-424f-808d-c943398211be">

**Layout**
```svelte
<script>
    export let data;
    import { onMount } from "svelte";

    import Header from "../lib/organisms/Header.svelte";
    import Over from "../lib/organisms/Over.svelte";
    import Expertise from "../lib/organisms/Expertise.svelte";
    import Team from "../lib/organisms/Team.svelte";
    import Contact from "../lib/organisms/Contact.svelte";
    import Partners from "../lib/organisms/Partners.svelte";
    import PartnersLarge from "../lib/organisms/PartnersLarge.svelte";
    import Footer from "$lib/organisms/Footer.svelte";
    

    onMount(() => {});
</script>
```

**Importen van molecules of organisms.**

```svelte
import Grot from "../molecules/Grot.svelte";
import Waterkwaliteit from "../molecules/Waterkwaliteit.svelte";
import Klimaatadaptatie from "../molecules/Klimaatadaptatie.svelte";
import Brain from "../molecules/Brain.svelte";
```
# 3. Bouwen🛠

**Taken**

- [ ] Opdelen in Atomic design
- [ ] Images footer kleiner
- [ ] Maaike helpen met darkmodes

**Images footer/grot kleiner**

Ik heb enkele optimalisaties doorgevoerd om de prestaties van de website te verbeteren. Concreet heb ik de illustratieafbeelding in de footer verkleind door de breedte en hoogte aan te passen. Daarnaast heb ik een alt-attribuut toegevoegd en een ARIA-label geïmplementeerd. Verder heb ik de hoogte van de footer en de wateranimatie aangepast om de algehele gebruikservaring te verbeteren.

```svelte
  <img
    class="cave-ground"
    src="/assets/footergrot1.png"
    alt="Grot Illustratie"
    loading="lazy"
    height="350px"
    width="100%"
    aria-label="Cave Ground Illustration"
  />
```
<img width="349" alt="Schermafbeelding 2024-01-16 om 14 24 23" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/4a1dff73-80ef-4a51-8851-c289ca5ebf40">

**Spinner loader toegevoegd voor CLS**
De spinner loader staat in app.html (De loader is nog niet klaar)
```svelte
<body data-sveltekit-preload-data="hover">
<!-- preloader section -->
<div class="preloader">
<div class="preloader">
    <div class="sp-loading sp-loading-circle">
      <div class="spinner-circle1 spinner-circle"></div>
      <div class="spinner-circle2 spinner-circle"></div>
      <div class="spinner-circle3 spinner-circle"></div>
      <div class="spinner-circle4 spinner-circle"></div>
      <div class="spinner-circle5 spinner-circle"></div>
      <div class="spinner-circle6 spinner-circle"></div>
      <div class="spinner-circle7 spinner-circle"></div>
      <div class="spinner-circle8 spinner-circle"></div>
      <div class="spinner-circle9 spinner-circle"></div>
      <div class="spinner-circle10 spinner-circle"></div>
      <div class="spinner-circle11 spinner-circle"></div>
      <div class="spinner-circle12 spinner-circle"></div>
    </div>
  </div>	
<div style="display: contents">%sveltekit.body%</div>
<script>
    // Preloader JS
    document.addEventListener("DOMContentLoaded", function () {
      // Hide the loader when the page is done loading
      document.querySelector('.preloader').style.display = 'none';
    });
  </script>
</body>
```
**Op alle afbeeldingen door de website heen heb ik lazy loading, width, height en alt toegevoegd voor performance.**

```svelte
// Voorbeeld uit Brain.svelte
<img class="border-radius-img" src={item.image.url} alt="Foto Illustratie" loading="lazy"width="100px" height="100px"/>
```
**Na deze aanpassingen heb ik de website nog keer getest hier zijn de resultaten.**

<img width="461" alt="Schermafbeelding 2024-01-23 om 16 00 57" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/9e649bdb-0c98-4cdc-8c3e-169ca030fc25">

Ik heb nog de website voor accessibility getest op Polypane en ik kwam tegen dat we weinig aria-labels worden gebruikt. Heb eerst de website getest hier zijn de resultaten.

<img width="416" alt="Schermafbeelding 2024-01-18 om 20 45 55" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/000da7eb-9885-439f-8e1d-0490146d44ff">


**Before** 
De blauwe border met tekst geven aan waar aria-label wordt gebruikt.

<img width="141" alt="Schermafbeelding 2024-01-18 om 21 02 56" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/d19750be-3fa4-4713-99a7-5e399a7d1dbe">

**After** 

<img width="143" alt="Schermafbeelding 2024-01-18 om 21 01 19" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/4e194857-7c9d-43f3-9cee-ca1062fef314">

**Voorbeeld code Aria-label bij navaar component**

```svelte
   <ul class="menu">
    <li><a href="/#over" aria-label="Over">Over</a></li>
    <li><a href="/#expertise" aria-label="Expertise">Expertise</a></li>
    <li><a href="/#team" aria-label="Team">Team</a></li>
    <li><a href="/kennisbank" aria-label="Kennisbank">Kennisbank</a></li>
    <li><a href="/projecten" aria-label="Projecten">Projecten</a></li>
    <li><a href="/kaart" aria-label="Kansenkaart">Kansenkaart</a></li>
    <li><a href="/#contact" aria-label="Contact"><span>Contact</span></a></li>
   </ul>
```

**Test resultaten op na aria-labels toegevoegd.**

<img width="433" alt="Schermafbeelding 2024-01-18 om 20 46 30" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/d9f25a66-d19f-46b8-bd7f-5b6e11c6a821">

**:Focus**

Ik heb :focus toegevoegd aan buttons, zodat gebruikers met behulp van tabulatietoetsen door de website kunnen navigeren. Voor het hamburgermenu heb ik tabindex="0" toegevoegd aan zowel de checkbox (menu-button) als het label (menu-icon) om ze focusbaar te maken in de natuurlijke tabvolgorde. Daarnaast heb ik een JavaScript-functie genaamd toggleMenu toegevoegd, die wordt aangeroepen wanneer de Enter-toets wordt ingedrukt op het label. Het attribuut role="button" is toegevoegd aan het label om aan te geven dat het als een knop fungeert. Door css de achtergrond kleur veranderd zodat de gebruik kan zien waar hij zich bevindt.
```html
 <label class="menu-icon" for="menu-button" tabindex="0" role="button" aria-label="Toggle Menu" on:keydown={e => e.key === 'Enter' && toggleMenu()}>
```
```css
/* Focus styling */
nav li a:focus {
    background-color: var(--darkblue);
    color: white;
  }

  nav .menu-button:focus {
    outline: 2px solid var(--darkblue);
    outline-offset: 4px;
  }

  nav .menu li a:focus {
    background-color: var(--darkblue);
    color: white;
  }
  nav .menu-button,
  nav .menu-icon {
    cursor: pointer;
  }
```
```js
<script>
    export let data;
    
    const toggleMenu = () => {
      const menuButton = document.getElementById('menu-button');
      menuButton.checked = !menuButton.checked;
    };
  </script>
```



### Handmatige test
**Tabben**
Navbar
<img width="1440" alt="Schermafbeelding 2024-01-23 om 16 05 08" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/483de26a-d393-43e2-851d-3f89eb717bc5">

Hamburger menu
<img width="116" alt="Schermafbeelding 2024-01-23 om 16 11 37" src="https://github.com/sannevanseeventer/FDND-FinalSpatwater/assets/112856019/5073cf94-6e5f-4271-8e55-8682ed410432">

**Screenreader**
<img width="1380" alt="Schermafbeelding 2024-01-24 om 11 15 42" src="https://github.com/zenitba/FDND-FinalSpatwater/assets/112856019/c6b64019-a634-4995-8d1d-8a21fb3eb03c">
