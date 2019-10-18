# Concept creation

At the start of the week i did some brainstorming on my concept. After taking a look in het Tropenmuseum i noticed there are a lot of music instruments from different cultures to be found. As i am a big fan of music i decided that my concept would involve these instruments. The app will be for musicians looking for inspiration in cultural music. The user can select continents and filter through continents to find instruments they find interesting.

# Ember

![Ember logo](https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwiupsronKXlAhUDY1AKHWLPANkQjRx6BAgBEAQ&url=https%3A%2F%2Femberjs.com%2Flogos%2F&psig=AOvVaw29AVNOKoJCuoBpWGqbeAoj&ust=1571468039872207)

I did the Ember tutorial to get familiar with Ember. After building the tutorial website i decided to start over and start making my concept site from scratch. I set up some of the routes and templates my app will need. I filled some of the templates with mockup data to work with for now. After setting up the "boilerplate" for my app i pushed my first commits to my github repo. After this i tried to deploy my app to Heroku which succeeded, so i don't have to worry about that anymore.

# SPARQL

![SPARQL logo](https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwit192PnaXlAhUBb1AKHVDLB0AQjRx6BAgBEAQ&url=http%3A%2F%2Fcygri.github.io%2Frdf-logos%2F&psig=AOvVaw3mmNKN_PATA4K9lCCk6NbV&ust=1571468118830901)

After the lecture we got from Ivo i started to try writing a query to get all music instruments, the countries they come from, the title and names out of the database. I had some struggles writing the query but in the end i was able to get some of the data i need for my application out of it. It's still not exactly what i want but i think i'm starting to get there.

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


![SPARQL table](https://imgur.com/a/bCL6Xgx)

# Conclusion

At the start of this week i wasn't sure whether things would work out and wheter i would be on s

