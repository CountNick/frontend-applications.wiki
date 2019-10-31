# Concept creation

At the start of the week i did some brainstorming on my concept. After taking a look in het Tropenmuseum i noticed there are a lot of music instruments from different cultures to be found. As i am a big fan of music i decided that my concept would involve these instruments. The app will be for musicians looking for inspiration in cultural music. The user can select continents and filter through continents to find instruments they find interesting.

# Ember

![Ember logo](https://emberjs.com/images/brand/ember_Tomster-Lockup-b368131eb80ecbcbaf2d23fd4cb27295.png)

I did the Ember tutorial to get familiar with Ember. After building the tutorial website i decided to start over and start making my concept site from scratch. I set up some of the routes and templates my app will need. I filled some of the templates with mockup data to work with for now. After setting up the "boilerplate" for my app i pushed my first commits to my github repo. After this i tried to deploy my app to Heroku which succeeded, so i don't have to worry about that anymore.

# SPARQL

![SPARQL logo](http://cygri.github.io/rdf-logos/png/shacl-128.png)

After the lecture we got from Ivo i started to try writing a query to get all music instruments, the countries they come from, the title and names out of the database. I had some struggles writing the query but in the end i was able to get some of the data i need for my application out of it. It's still not exactly what i want but i think i'm starting to get there. I used some of [the examples made by Ivo](http://demo.netwerkdigitaalerfgoed.nl/stories/hackalod2019/nmvw/index.html) 

```
SELECT ?cho ?placeName ?title ?type ?description ?picture WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .`
  
  	VALUES ?type { "muziekinstrument" "strijkinstrument"}
  
  	?cho dct:spatial ?place;
    dc:type ?type;
    dc:title ?title;
  	dc:description ?description;
  	edm:isShownBy ?picture.
 
`}
```


![SPARQL table](https://i.imgur.com/fxuXqVA.png)

# Conclusion

At the start of this week i wasn't sure whether things would work out and whether i would be on schedule. Everything turned out quite okay though. I did have some troubles with Ember and getting the results of the SPARQL query in my app. I decided to tackle this issue next week.  

