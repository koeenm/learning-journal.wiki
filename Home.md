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

Ook heb ik een schets gemaakt voor de squad page ontwerp:

<img src="https://github.com/user-attachments/assets/36ab96af-2668-462f-a1eb-3b322afa7c9c" width=600 > 


# 04/09

Vandaag hebben we met het groepje onze schetsen uitgekozen. Uiteindelijk zijn we voor een soort pakketjesdienst gegaan. De bedoeling is dat er twee pakketjes zijn en wanneer je op een pakketje klikt dan word deze uitgepakt en krijg je de personen uit die klas van het pakketje te zien.

Justus heeft een college gegeven over svelte en sveltekit en heeft een demo gegeven hoe je een project op kan starten. Ik had dit gisteren ook al gedaan door middel van de tutorial. 

We hadden onze squadpage project alvast klaargezet maar mij lukte het niet om de site lokaal te laten draaien, toen liet robin mij zien hoe ik dat on fixen:

Om de site werkend te laten worden heb je dit met `.env` nodig

<img width=600 src="https://github.com/user-attachments/assets/82b5ca7a-200e-46be-a798-6b249d6c25e0">

# 05/09

Vandaag wil ik verder gaan met het zelf beter onder de knie krijgen hoe ik een svelte project aanmaak en starten met een projectje die ik ondersteun door middel van svelte.

## Svelte project opzetten

Ik ben begonnen met 2 keer een nieuw project te maken ik had ze alleen in het verkeerde mapje gezet maar het is allemaal goed gekomen. Het principe is heel simpel. Je changed de directory naar de juiste mapje in de command line. Dan is het enige wat je in hoeft te typen daarna `npm create svelte@latest` hierna krijg je een paar opties om uit te kiezen om je project op te starten. Daarna installeer je npm door middel van `npm install` in te typen in de command line en tot slot open je je project `npm run dev -- --open`

## Component aan pagina toevoegen

Ik ging proberen een component toe te voegen aan mijn 'main' pagina. Ik starte snel een nieuw project op via de command line en ben toen op de main pagina gestart met de titel 'ADSB'.

![image](https://github.com/user-attachments/assets/ab2d1627-62e5-4858-8242-dbc79330bfe3)

Dat zag er zo uit na styling:

<img width=600 src="https://github.com/user-attachments/assets/f961bab1-1d02-4ad6-93ae-c035d70f4f6e">

Hierna maakte ik een tweede route aan. Ik noemde deze 'jeans.svelte'. 

Ik heb deze als titel in het bestand 'Jeans' geschreven.

Daarna voeg ik in mijn hoofdpagina de volgende regels toe:

In de script schrijf ik:

``` js
<script>
    import Jeans from './jeans.svelte';
</script>
```

En dan schrijf ik, op de plek waar ik het component wil hebben:

```
<Jeans />
```

En dan krijg ik dit als eindresultaat:

![image](https://github.com/user-attachments/assets/97a53380-464a-4783-8366-2d61246523c4)

De styling is ook anders omdat in svelte de styling per component is. Tenzij ik een global.css gebruik, maar ik ben er nog niet achter hoe dat precies werkt.

# 06/09

## Eerste jaars reviews

We gingen vandaag code en design reviews doen voor de eerste jaars hun profile card. Ik heb een aantal issues ingeschoten:

- https://github.com/Nyathene/your-tribe-profile-card/issues/7
- https://github.com/saschavanvliet/your-tribe-profile-card/issues/4
- https://github.com/OFRqq/your-tribe-profile-card/issues/5
- https://github.com/ryryesther/your-tribe-profile-card/issues/5
- https://github.com/Ravirkt/visitekaartje/issues/3

## Components bewaren

Wanneer je components meerdere keren wilt gebruiken kan je dat het beste in de `lib` opslaan. Dan kan je heel simpel hiernaartoe navigeren door middel van $lib/.. .
Wanneer je een component maar op 1 pagina gebruikt dan kan je die ook gewoon naast de pagina zelf opslaan. In de route map komen de verschillende pagina mapjes.

## Squadpage feedback

We gingen ook feedback geven over de squadpage van andere groepjes: 

- https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues/2
- https://github.com/zoepje/your-tribe-for-life-squad-page/issues/6

# 08/09 

Ik ging het visitekaartje proberen te maken in svelte. Het is wel echt weer inkomen om te werken met html enzo maar nu verloop van tijd lukt dat wel.

## Navigeren

Ik heb ook een navigatie gemaakt van de homepagina naar de visitekaartje pagina:

``` html
<a href="/profilecard">Visitekaartje</a> 
```

en weer terug:

``` html
<a href="../">Terug</a>
```

Dit is heel simpel. Ik heb een mapje aangemaakt in het route mapje. Dat mapje heette profilecard en dat hoef je dan verder alleen nog maar in te typen en je navigeert er heen.

![image](https://github.com/user-attachments/assets/e9190317-910b-4c22-aca6-e68bb4d83a7e)

## Image uit lib

Ik ging ook uittesten hoe je een plaatje dat niet uit de data base komt kan inladen. Dat werkt een beetje anders dan normaal.

Als eerste maakte ik een mapje aan in de `lib`. En in dat mapje zette ik het plaatje.

![image](https://github.com/user-attachments/assets/dac53c25-86be-40c4-b0f9-b59955d85b49)

Daarna schreef ik in het script dat ik `avatar` wil importeren uit dat mapje. Avatar is de naam die ik er aan gaf, maar je kan dit alles noemen wat je wilt.

``` html
<script>
    export let data;
    import avatar from '$lib/pics/avatar.jpg'
</script>
```

En nu kan je heel simpel de `avatar` in de img src zetten:

``` html
<img src="{avatar}" alt="avatar">
```

# 09/09

We hadden vandaag een workshop werken met figma

![image](https://github.com/user-attachments/assets/c1625ad6-0088-4b1e-84e7-922809367b05)

Dit is handig om te onthouden

We gingen componenten maken en styles definieren zodat je die later kon hergebruiken. Dat vind ik heel makkelijk werken. Het kost wel eventjes om dat allemaal klaar te zetten maar het is het zeker waard. Ik denk door deze workshop dat het gebruik van figma me heel erg kan helpen met het voor ogen krijgen van een ontwerp. Hierdoor kan je precies maken wat je wilt, en dan heb je een uitstekend voorbeeld voor wanneer je het gaat coderen.

Hierna gingen we met het groepje aan de slag met het creeren van een figma bestand voor de overzichtspagina van onze squadpage.

# 10/09

Vandaag ben ik bezig met de squad page. Ik werk op mijn eigen branch waar ik een overzichtspagina maak en een pagina wat wat meer gedetailleerd is. Zodat ik sveltekit wat beter onder de knie krijg. Ik heb afgelopen week gewerkt aan een detailpagina. Ik heb een soort van brief gemaakt en hierop persoonlijke informatie gezet:

![image](https://github.com/user-attachments/assets/fd60caca-bf56-485b-b3a9-512ab1d96b88)

Het is nu nog heel basic en niet super mooi ofzo maar ik wil eerst de basis hebben staan.

## Overzichtspagina {#each}

Vandaag ben ik bezig gegaan met het maken van de overzichtspagina waarop je alle verschillende leerlingen ziet. 

Ik heb een beetje gespiekt in de code van anderen en daarvandaan heb ik geleerd dat je heel makkelijk benaming om kan zetten: 
(dit kon ik ook vinden in de [docs](https://docs.directus.io/blog/getting-started-directus-sveltekit.html)

``` html
{#each data.persons as person}

{/each}
```

En hier zie je al dat ik een forEach loop open. Hierin zet ik alle informatie die ik wil laten tonen van de mensen uit de squads:

``` html
	<ul>
		{#each data.persons as person}
			<a href="/profilecard">
				<li>
					<h2>{person.name}
					{person.prefix}
					{person.surname}</h2>
					<img src="{person.avatar}" alt="{person.name}">
				</li>
			</a>
		{/each}
	</ul>
```

## Specifieke id

Deze link kan ik gebruiken voor specifieke id aangeven

https://docs.directus.io/blog/getting-started-directus-sveltekit.html#create-blog-post-listing-1

# 12/09

Vandaag wil ik dus de specifieke id gaan ondervinden en wil ik een if statement maken waardoor er wanneer iemand geen profielfoto heeft op de squadpage er een vervangende foto voor in de plaats komt.

 


