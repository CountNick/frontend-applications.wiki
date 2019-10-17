# Concept creation

Created a concept

# Ember

I did the Ember tutorial to get familiar with Ember. After building the tutorial website i decided to start over and   start making my concept site from scratch. 

# SPARQL

After the lecture we got from Ivo i started to try writing a query to get all music instruments, the countries they come from, the title and names out of the database. I had some struggles writing the query but in the end i was able to get some of the data i need for my application. It's still not exactly what i want but i think i'm starting to get there.

`SELECT ?cho ?placeName ?title ?type ?description ?picture WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .`
  
  	VALUES ?type { "muziekinstrument" "strijkinstrument"}
  
  	?cho dct:spatial ?place;
    dc:type ?type;
    dc:title ?title;
  	dc:description ?description;
  	edm:isShownBy ?picture.
 
`}`


![SPARQL table](https://imgur.com/OJHNsjI)

