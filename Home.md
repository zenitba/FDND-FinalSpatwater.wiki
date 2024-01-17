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

## Bouwfase 👩🏾‍💻

**Images footer kleiner**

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

**Opdelen in Atomic design**



## 4. Testen🧪 

## PE

## Performance

## Accessibility

## User test

## Mobiele devices

## Code review
