Welcome to the learning-journal wiki!

Ik wil de komende tijd Sveltekit leren te gebruiken en goed op een rijtje hebben hoe het werkt en waar het voor dient.
Ik wil ook beter javascript onder de knie krijgen.
Ik wil ook bekender worden met het gebruik van de command line.

# 02/09

## Eerste schooldag opdracht

### Formuleer leervragen

- Formuleer twee of drie leervragen als uitgangspunt voor deze sprint

``` protip: denk aan de gedragscriteria en aan technische uitdaging ```

hoe werkt svelte? <br>
hoe plan ik mijn tijd beter in?

## Individuele opdracht

We moeten gaan werken met Sveltekit. De bedoeling voor deze week is dat we de tutorial gaan doen en daarnaast dingen gaan uitproberen met sveltekit.

## Leertaak / groepsopdracht

Met mijn groepje gaan we een squadpage maken. We hebben vandaag afspraken gemaakt en een teamcanvas ingevuld. We gaan met een projectboard werken om zo de taken te verdelen en makkelijk over bepaalde onderdelen/onderwerpen updates te vermelden en feedback te geven door met issues te werken.
We hebben afgesproken aanstaande woensdag de eerste schetsen voor de squadpage af te hebben en daarna bepalen we welke schets, of welke delen van de schetsen we gaan gebruiken om mee te werken.

# 03/09 

## Sveltekit

Ik ga vandaag beginnen met de sveltekit tutorial. Ik was er vlak voor de zomer al mee begonnen en toen was ik gestopt toen ik gerickrolled werd.

### Wat is svelte?

Svelte is een tool voor het bouwen van websites en web applicaties. Je kan met svelte makkelijk componenten bouwen die samen een geheel worden.

Een component is een herbruikbaar stukje code waarin html, css en javascript zit. In een svelte project zullen deze 3 talen dus alledrie in een ``` .svelte ``` file zitten. Wanneer je in een bepaalde file bijvoorbeeld een `<p>` element styled dan zal deze styling alleen toegepast zijn binnen deze file.

Om een component in een andere component te zetten kan je dit gebruiken:

``` 
<script>
	import Nested from './{name}.svelte';
</script>
```

Daarna moet je in hetzelfde file nog ` <Nested /> ` schrijven om de import te linken.

Deze benaming zoals 'Nested' kan je met hoofdletters schrijven. Zodat je makkelijker onderscheid kan maken tussen deze benamingen en html benamingen.

## Command line

Als je een path file wilt vinden maar er zit een spatie in moet je deze tussen quotation marks " " schrijven. 

Ik ben nu aan het leren op de command line te schrijven.

<img src="https://github.com/user-attachments/assets/2bdf94fb-3a38-41cd-805b-f259d87e60a2" width=600 > 

Ik ga er wel vanuit dat ik niet telkens opnieuw cd hoef in te typen om naar een bepaalde path te gaan maar het is nog een leerproces

Door deze code op de command line heb ik dit gemaakt in mijn folder:

<img src="https://github.com/user-attachments/assets/a244b221-bcf4-452c-80d4-0c8d5fe448ba" width=600 > 

# 04/09

Om de site werkend te laten worden heb je dit met `.env` nodig

<img width=600 src="https://github.com/user-attachments/assets/82b5ca7a-200e-46be-a798-6b249d6c25e0">



