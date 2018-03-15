In order to understand this (and any) project, you need to know the data structure. It so happens that I have structured and built the data source of the app, but it might as well have been someone else. I built it a long time ago and have to read the documentation and explore the data now in order to understand the structure, possibilities and restraints of the web service (it is a GET-only REST web service). And I cannot access or update the source code anymore.

Anyone may read and explore (and use!) the web service themselves, so a mere documentation will be redundant. Instead, I will explain what the web service makes possible, and what not. Looking back, the design has been based on some assumptions about how the web service should and will be used. One assumption seems to be that nobody would want to load the entire collection in one call. Maybe performance wasn't up to such relatively large data in 2013. I don't know. Fact is that you may fetch a complete listing of the letters in one call (not providing any arguments to the web service), but the list only contains the ID and URI of each letter. That is useful, if you want a list of valid letter ID's for some sort of paging or next-prev-navigation without empty results, as the line of ID's hat empty slots. That is definitely based on an assumption about how someone would build their application.

To my defense, I didn't just design the web service myself. I designed it in coordination with the stakeholders (the university and the city museum of Odense, Denmark). It is also worth mentioning that the main purpose of the service was a data migration into another backend. Enabling using it as a web service for apps is a spin off product. I just found the solution more meaningful like that. At the time, nobody knew how and with what technologies anybody was going to pull the data and make the migration. By the way, when that happens, this app will not make much sense anymore, as new data only will be accessible in the new system. The web service will probably be shut down.

Due to the data structure, following features are not possible. Or, they cannot be built without ugly, bad performing workarounds, and I don't want to do that. The website offers those features. Some are great, others less important:

- [Search](http://andersen.sdu.dk/brevbase/find/)
- All letters in a selected language, e.g. [English](http://andersen.sdu.dk/brevbase/oversigt.html?brevsort=Dato&sortorder=asc&start=0&limit=250&sprog=eng)
- Labeling letters if they have the letter text itself (and not only the metadata) in letter lists
- Lists of letters from selected sources or collections. Many letters are in [private collections or libraries and museums around the world](http://andersen.sdu.dk/brevbase/index.html#kilder).

## Components and Composition

A well, or even 'correctly' structured web service / JSON feed should map nicely and directly to the app component structure. As I already mentioned, that is not entirely the case here. The web service does not offer one big feed containing it all, pre-structured for our app. Instead, we need to make separate calls to three different services. Only two of them are mandatory for the core features: People and letters. The third, the bibliography service, can be called, if a user want more information about referenced literature.

I may upload a picture of the design mock later. For now, I will just (it is one step farther on the way to salvation/understanding and describing the structure, though) depict the tree structure with an unordered list. At this step, I will not go too much into detail with the widget features (promising too much too early).

- Page / the app
  - The fetcher of people and letters.
  - User input
    - Person
    - Date/time
    - ID
  - Table of letters
    - Headings (possibly functional, offering options to sort the table)
    - Letter row
      - Sender
      - Receiver
      - Date
  - Letter
    - Header with sender, receiver and date. The language of the letter will just be set as a `lang` attribute on the element, improving the app experience for people using screen readers.
    - Content of the letter (text).
    - Metadata: Notes on the source, references to alternative sources, and to secondary literature.

That's it.


### (More) Notes on the Components:

The user input Person is named Person, because the web service only offers the possibility to get letters to and from a person. It is not possible to select two people and get their correspondence. Selecting any other person than the main character, Hans Christian Andersen, and getting all letters to and from that person is very useful, as you will see, and the simplicity of the input is nice.

Date/time is a field with surprises, because the data aren't so coherent and predictable as you might expect. In real life, there are often exceptions. In this context, the date is not known in every case. The data come from old handwritten letters, mostly in some sort of blackletter, often written in more than one direction and all the way to the margins, because paper was expensive. Sometimes, there is a date on the letter, and sometimes it is legible. Sometimes we only know the year, in other cases wo only know the day or month. In many cases, scholars have had to reconstruct past events in order to argument for a certain dating of a letter (yes, that is one sense of the word 'dating').

The web service API supports fetching lists of letters with uncertain parts of the date, or lists of letters from a period of time (a month or a year). The latter is done by omitting the day and or month. The format is `YYYY-MM-DD`, so a list of letters from 1850 would be fetched at `http://andersen.sdu.dk/service/letters/date/1850`. Add month (e.g. `-12` for December) in order to get letters from a certain month. In order to get a list only with uncertainly dated letters, you should not omit the year, month or day, but put use noughts in their respective slots. Example: Letters from September in any year: `http://andersen.sdu.dk/service/letters/date/0000-09`. All of this is documented at [http://andersen.sdu.dk/service/index_e.html](http://andersen.sdu.dk/service/index_e.html).

The sorting of the data in the web service is not documented. Fortunately, the web service seems to do the date sorting for us.

ID; The letters have ID's and can be reached under simple URL's. You may also enter an ID in an input field at the website in order to get the letter. The ID's have found their way into references in printed literature, and an app should offer the option of entering an ID and get a letter back.

The List of letters is a core feature of the web service and the website, and the web service matches the Letter Row component very nicely. I wanted to make the table scrollable in order to limit its height, because it serves as a list of clickable links that make a piece of primary content display: A letter. I also wanted a responsive and accessible table and ended of combining the great advice of [this blog post](http://adrianroselli.com/2017/11/a-responsive-accessible-table.html) and this [comment on Stack Overflow](https://stackoverflow.com/questions/23989463/how-to-set-tbody-height-with-overflow-scroll). The classic trick is to wrap the table in an element and limit the height and let overflow: auto on that element. The letter list has no wrapper element, and the table is not scrollable, only the table body. That makes the table column headers seem 'sticky', but they are not. Also, there is no need for extra elements. The table is just a valid table holding table content and with a little meta information (caption, ARIA, tab index) for improved accessibility. The tricks are entirely CSS.

The content of a letter header repeats that of a letter row. That may seem redundant at first sight (and it did to me), but the UI of the element is not. A letter row acts as one single element that can be clicked in order to display the letter it references. In a letter header, the Person elements can be clicked individually in order to display more information about that person. The letter header must be able to handle cases with multiple or missing senders and receivers.

The names of the Sender and the Receiver are part of the JSON of the lists of letters, so maybe these fields must not be separate components, but it should be possible to click a name in order to get more details about a person. In that case, they must be fetched with a web service call.

The date must be transformed from the `YYYY-MM-DD` format into a nicer format, and it must be able to handle invalid dates; The date format has been hacked in order to be able to represent unknown data with naughts (year, month and/or day). Examples: 0000-12-24 for Dec 24 in an unknown year, 1827-08-00 for an unknown date in 1827. Some letters have no date at all.

Metadata; Other sources of a letter may be original manuscripts or scanned in images in other (offline) collections. The literature references is a collection of ID's that refer to an online bibliography which can be called in the aforementioned third web service in order to get detailed information.