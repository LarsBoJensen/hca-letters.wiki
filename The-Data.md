In order to understand this (and any) project, you need to know the data structure. It so happens that I have structured and built the data source of the app, but it might as well have been someone else. I built it a long time ago and have to read the documentation and explore the data now in order to understand the structure, possibilities and restraints of the web service (it is a GET-only REST web service).

Anyone may read and explore (and use!) the web service themselves, so a mere documentation will be redundant. Instead, I will explain what the web service makes possible, and what not. Looking back, the design has been based on some assumptions about how the web service should and will be used. One assumption seems to be that noone would want to load the entire collection in none call. Maybe performance wasn't up to such relatively large data in 2013. I don't know. Fact is, that you may fetch a complete listing of the letters in one call, but the list only contains the ID and URI of each letter. That is useful, if you want a list of valid letter ID's for some sort of paging or next-prev-navigation without empty results. That is definitely based on an assumption about how someone would build their application.

To my defense, I want to mention that I didn't just design the web service myself. I did that in coordination with the customer (the city museum of Odense, Denmark). It is also worth mentioning that the main purpose of the service was a data migration into another backend. Enabling using it as a web service for apps is a spin off product.

Due to the data structure, following features are not possible. Or, they cannot be built without ugly, bad performing workarounds, and I don't want to do that. The website offers those features. Some are great, others less important:

- [Search](http://andersen.sdu.dk/brevbase/find/)
- All letters in a selected language, e.g. [English](http://andersen.sdu.dk/brevbase/oversigt.html?brevsort=Dato&sortorder=asc&start=0&limit=250&sprog=eng)
- Labeling letters if they have the letter text itself (and not only the metadata) in letter lists
- Lists of letters from selected sources or collections. Many letters are in [private collections or libraries and museums around the world](http://andersen.sdu.dk/brevbase/index.html#kilder).

## Components and Composition

A well, or even 'correctly' structured web service / JSON feed should map nicely to the app component structure. As I already mentioned, that is not entirely the case here. The web service does not offer one big feed containing it all, pre-structured for our app. Instead, we need to make separate calls to three different services. Only two of them are mandatory for the core features: People and letters. The third, the bibliography service, can be called, if a user want more information about referenced literature.

