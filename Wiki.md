# Mijn tech-stack
Ik gebruik deze sprint het CMS 'sanity.io' en de framework 'nuxt.js'.

## Keuze/Analyse
We begonnen de sprint met het onderzoeken welke frameworks en CMS's er eigenlijk zijn. Ik keek eerst naar de bekendste, maar degene die me het meeste opviel was het CMS 'sanity.io'. Ik zocht er wat meer informatie over op en het zag er best overzichtelijk uit. De voordelen van dit CMS komen aardig overeen met hygraph, wat we hiervoor gebruikt hebben. Dit zijn voordelen zoals: realtime-collaboration, eenvoudige integratie met frameworks en het maken van custom document types. 

Na het kiezen van mijn CMS moest ik een framework kiezen. Ik zocht op internet welke frameworks goed samenwerken met sanity. Het bleek dat sanity met vrijwel elk framework werkt, maar de documentatie was groter bij een aantal frameworks, waaronder nuxt. Nuxt was nog niet gekozen door mijn team, dus de keuze was al snel gemaakt. Wat extra vertrouwen gaf in mijn keuze was dat ik hoorde dat nuxt qua werking op sveltekit leek, wat ik hiervoor ook al had gebruikt.

## Ontwerpen
Als ontwerp heb ik de pagina gebruikt die ik al eerder voor de opdrachtgever heb gemaakt.

## Proces setup
Het opzetten van sanity en het verbinden van het CMS met nuxt, was een stuk lastiger dan ik van te voren gehoopt had. Marco, Trisjan en ik hadden allemaal problemen bij het opstarten van onze projecten en we hielpen elkaar op discord. De setup van sanity was heel simpel; je maakt via de terminal een nieuw sanityproject aan door `npm -y create sanity@latest` in te voeren en de stappen te doorlopen. Daarna wil je het project verbinden en hier begon de verwarring. De [documentatie](https://www.sanity.io/docs/connect-your-content-to-nuxt3) gaf aan dat je een github-repository moest clonen naar je code en vervolgens `npm install` en `npm i @nuxtjs/sanity` in de terminal moest invoeren. Jammergenoeg werkte dit niet en na veel zoeken waren we op de missende stap gekomen: het invoeren van `npx nuxi init` in de terminal.

Je hebt nu twee mapjes: 1 voor het CMS en 1 voor de framework waar je de frontend mee regelt. Om de twee officieel te koppelen voer je in 'nuxt.config.js' de juiste projectId in die te vinden is in je sanity project management. Voor beide mappen moet je een terminal openen, zodat je door middel van `sanity start` en `npm run dev` de CMS en pagina tegelijkertijd lokaal op kan starten.

## Eerste stappen met de tech-stack
Het eerste wat je doet met sanity is content aanmaken. Ik heb tijdens het volgen van de documentatie als voorbeeld een huisdier aangemaakt. Ik maakte in de map 'schemas' een nieuw bestand genaamd 'pet.js' aan. Vervolgens voerde ik hier mijn content in:
``` js
export default {
    name: 'pet',
    type: 'document',
    title: 'Pet',
    fields: [
      {
        name: 'name',
        type: 'string',
        title: 'Name'
      },
      {
        name: 'height',
        type: 'string',
        title: 'Height'
      }
    ]
  }
```
Vervolgens zorg je in 'index.js' dat deze content teruggekoppeld wordt aan de CMS: 
```js
import pet from './pet'
export const schemaTypes = [pet]
```
Deze content is eigenlijk nog 'leeg' en moet ingevuld worden in je lokale sanity studio:
![image](https://github.com/IvarSchuyt/choices-choices-justify-your-tech-stack/assets/112855849/7b91d6ff-ed81-4f66-9105-596ee612d844)


In de nuxt-map ga je nu naar de juiste page en voeg je een query toe die de content weer ophaalt: 
```js
<script setup>
const query = groq`*[_type == "pet"]`;
const { data } = useSanityQuery(query);
</script>
```
Nu wordt het voorbeeld ingeladen op je frontend-pagina.
![image](https://github.com/IvarSchuyt/choices-choices-justify-your-tech-stack/assets/112855849/9d93f674-d9a4-49cc-b196-edd2c2078030)

## Integreren
Ik heb veel geprobeerd om deze repository live te krijgen. Na veel pogingen, vroeg ik advies aan Justus. Hij zei dat het misschien kwam doordat ik meerdere .gitignore files had in meerdere mappen. Op zijn advies maakte ik een nieuwe repository aan en zorgde ik dat ik maar 1 .gitignore had. Toen ik het probeerde te pushen kreeg ik deze melding (die ik voorheen ook al kreeg):

![image](https://github.com/IvarSchuyt/choices-choices-the-tech-stack/assets/112855849/24bfc2c6-32c3-45e1-8168-56bf2299307b)

## Testen
Toen ik goed op weg was met het maken van de pagina, deed ik een lighthouse test. Na het doen van een lighthouse test voor desktop en mobiel schrok ik een beetje. De performance van mijn pagina was erg slecht. Ook kon de accessibility een stuk beter. Nadat ik dit probleem aan Marco vertelde, zei hij dat ik gewoon handmatig een head (met een language en een title) in mijn pagina kon zetten. Dit loste al mijn problemen in 1 klap op.

![image](https://github.com/IvarSchuyt/choices-choices-the-tech-stack/assets/112855849/20b7a6aa-44df-4e07-bead-95d92b7df797)
![image](https://github.com/IvarSchuyt/choices-choices-the-tech-stack/assets/112855849/bdffe717-0a9f-4990-8a82-6988cc2e1b39)

