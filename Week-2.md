In our week off i managed to get the data i wanted out of the database in my app through Laurens' example.
On Monday i realised that it was not possible to get my query to find record in the following matter: continents > regions > countries > places > music instrument images > music instrument information. It actually took quite a long while before i realised this wasn't possible. After talking to Robert and Thomas about this i realised i had to adjust my concept to something that was possible to make. I remembered i was talking to Kim who also was making a webapp about music instruments, and remembered she showed me how to write a query which looks for the category. I decided to try my look writing a query that gets the data from the category music and see what i could do with it. I did some reading about Ember components, and managed to make my first two components. One component responsible for the music instruments and one for the regions. 

In the end i decided to just stick with my guns and keep my old concept, i decided to use different queries for eacht continent and ende up with the following SPARQL query:

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cho ?title ?type (SAMPLE(?description) AS ?firstDesc) (SAMPLE(?img) AS ?instrumentImg) ?continent ?region ?placeName WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster3> skos:prefLabel* ?place .
   	?place skos:prefLabel ?continent .
  
  VALUES ?type { "muziekinstrument" "strijkinstrument" "slaginstrument" "blaasinstrumenten"}
  
  ?cho dct:spatial ?placeNameLink;
    dc:type ?type;
    dc:title ?title;
  	dc:description ?description;
  	edm:isShownBy ?img.
  ?regionLink skos:prefLabel ?region.
  ?place skos:narrower ?regionLink.
  ?placeNameLink skos:prefLabel ?placeName.
  
  
  FILTER langMatches(lang(?title), "ned")
}
```
This query gets the continent of Afrika with the region, and place names the instruments come from.

I did some research on dynamically linking data from one component to another but didn’t have any succes making dynamic links. On Tuesday i wanted to dive deeper into this problem, but i didn’t manage to get it done as i was helping out some of my other teammates. On Friday while Chazz and I were walking to the supermarket i explained my frustrations about linking dynamically. Chazz came with the idea to make use of a click event on the items i had to filter on. I was happy to see that i now was able to click through my application, thanks to Chazz. But i still couldn't filter because every route was responsible of fetching the same query again. At home i tried my luck again with a controller, but again without succes. The documentation completely sucks for beginners as stated above.

## Sources

### Ember
- [Ember components](https://guides.emberjs.com/release/components/)
- [Ember components 2](https://guides.emberjs.com/release/components/)

### SPARQL
- [Laurens SPARQL example](https://codepen.io/Razpudding/pen/LKMbwZ)
