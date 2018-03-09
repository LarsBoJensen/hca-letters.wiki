## Background. What's it about?

HCALetters is (going to be) an app for browsing letters to and from HCA.

HCA = Hans Christian Andersen (* 2 April 1805 in Odense, Denmark; † 4 August 1875 in Kopenhagen).

Andersen is worldwide known and beloved as the author of fairy tales like The Little Mermaid, The Snow Queen and The Ugly Duckling. In his time, he was also recognized as a writer of novels, poems, drama, and travelogues. He traveled a lot and had many connections all over Europe.

Hans Christian Andersen is one of the worldwide best known men of his day in the sense that he left behind an unusual lot of biographical sources of knowledge: In the first place three autobiographies, ten volumes of diaries, and thousands of letters. This project is about the letters.

## App Ambition

The ambition of this project is to offer a progressive web app serving the letters of Hans Christian Andersen in a user friendly manner. The features are listed below.

The data source of the app is the REST<sup><a name="fnref1" href="#fn1">1</a></sup> web service at [andersen.sdu.dk/service/](http://andersen.sdu.dk/service/index_e.html). The service is a freelance project I build for the city museums of Odense, Denmark, in 2013. Its purpose is to make a migration of parts of the database of the Hans Christian Andersen Research Center possible without the need of a content freeze.

The web service is focused on knowledge collections / data that are updated frequently without any end in sight. At the core are [the letters](http://andersen.sdu.dk/brevbase/). The UI is unfortunately only available in Danish, although there are many [English letters](http://andersen.sdu.dk/brevbase/oversigt.html?brevsort=Dato&sortorder=asc&sprog=eng&start=0&limit=500) and letters in other languages. Two other data bundles are closely connected with the letters and are also part of the web service and of this app: [books](http://andersen.sdu.dk/forskning/bib/) and [people](http://andersen.sdu.dk/brevbase/person.html). Both of these resources are also only available on Danish web pages (state March 2018).

## Language and UI

It may seem inadequate that a university serves Danish-only websites. But keep in mind that resources have been and still are limited, and that andersen.sdu.dk is a database and website primarily for scholars. If you have that kind of interest in Hans Christian Andersen, chances are that you master Danish to some degree.

The app aims to offer an English UI in the first place, then Danish and/or other languages.

## Features

Features in paragraphs are in bold. Features in bullet lists are not emphasized, because they do not need to be emphasized.

### Defining Features

As mentioned above, the HCALetters app aims to be a [progressive web app](https://en.wikipedia.org/wiki/Progressive_web_app) (see also [Google's page on the subject](https://developers.google.com/web/progressive-web-apps/)), i.e. a website that **can be installed** and has other app-like features.

The HCALetter app must enable the user to **browse letters** from or to Hans Christian Andersen, and to achieve information about the letters; mainly sender(s), receiver(s), date, source (mostly a book or a collection), and notes about the letter.

### Necessary Features

Necessary features are features, without which the demands listed as defining features cannot be met. In other words, without these features there will be no HCALetters app. Many necessary features are implied by the defining features, but not mentioned. For example, there must be some way for a user to enter input in order to browse the letters. I find it too obvious to mention.

- A [service worker](https://developers.google.com/web/fundamentals/primers/service-workers/)

### Important Features

- Offline-first: The app should be build [offline-first](http://offlinefirst.org/), so that it can be accessed offline and deliver an in-app user experience instead of just being unavailable like an ordinary website when you are offline.

- SSL / secure connection. In order to offer the app as something, lay people (including most of the scholars who might like to use this thing) can use without getting the source code and run it on their own computer, it must be served online, and that must be via HTTPS, otherwise the service worker cannot be installed. That is a very reasonable, built-in security rule of the browsers that support service workers. You should not install anything you see.

- Letters to/from a person: The app should display lists of senders and receivers and let the user select a person and get a list of letters to and from that person.

- Letters from a date (range): The app should let the user select a single date or a date range and get lists of letters on that date or in that date range, regardless of senders and receivers.

- The app should allow the user to combine selections of a person and a date or date range and display a list of letters matching those conditions. **UPDATE 9 March 2018**: The web service offers that option, but I have decided to not offer it in the app. Selecting a person lists all letters to and from that person. You would only want to filter such a list in order to reduce its length, but that does not seem to be an issue. Additionally, I have decided to leave out Hans Christian Andersen from the person selection, as it would list almost every letter in the database. That does not offer any value, and it is a performance killer.

- Letter from an ID. The letters all have ID's. These ID's have found their way into printed literature, so it may well be that a user would want to enter an ID and fetch that letter.
 
### Nice to Have Features

- Push notifications: I want to enable push notifications so that users may be alerted when a letter is added to the database, without the need to sign up for an e-mail newsletter or even having to visit or reload the website/open the app.

- Multilinguality. It would be nice to add a language selector and enable the user to select his preferred UI language.

- The ability to save and access favourite letters and/or lists (queries) in the app.

- User feedback: If a user wants to send feedback or questions concerning a letter or a person in the database, it should be possible to enter a message and send it. If offline, it should be queued and sent when online. The message format is yet unknown. Maybe an e-mail.

- The app state mirroring the URL and vice versa. It would be cool, if you could share a URL that opens the app in the current state, thus opening displaying a certain selection of letters and/or a certain letter.

## Tech

I would like to build the app in at least two versions (for fun and for practice): One based on [React](https://reactjs.org/), and one based on [web components](https://www.webcomponents.org/) and [Polymer](https://www.polymer-project.org/), the latter version maybe using [material design](https://material.io/).

Also, I would like to get started with [TypeScript](https://www.typescriptlang.org/).

----------------------

<a name="fn1">1)</a> Representational State Transfer [↩](#fnref1)