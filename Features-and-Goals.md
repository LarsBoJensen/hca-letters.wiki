## Goals

- The coding style shall become uniform.

- In some cases, I should probably add another nesting level to the component tree. In others, I might flatten the tree. I have learned along the way, and there are more than one way to manage and pass states and properties. I will consider what is best practice. The structure should be scalable and easy to understand.

- I might add [Redux](https://redux.js.org/) to the project in order to handle app states. I have managed states and the passing of states with other means until now. I wanted to learn state handling without some large library. After all, the app is relatively simple. It should be possible to cope without too much magic. A combination of [React Router](https://github.com/ReactTraining/react-router) and [React Refetch](https://github.com/heroku/react-refetch) lets the app reload data from the web service and even lets state be mirrored in the URL. Having an URL is a very cool feature of web pages, and this is a web app, not a native app to be installed via an app store.

- The app should have tests, and the individual components should have tests.

- The components should not have undeclared dependencies. I am referring to CSS. All the components are using one global stylesheet that is referenced in the app component. I should most probably be using [CSS modules](https://github.com/css-modules/css-modules).

## Feats and flops of release 1.4.0

The app has most of the planned basic functionality:

- You can select a person or enter a date to get a list of letters. If you click a letter in such a list, the letter opens. It stays there, until you select another letter.
- If you happen to know the ID of a letter, you may enter it, hit a button and get that letter.
- The state of the app is pushed into the URL without reloading the page, using the HTML5 history API. And the app state mirrors the URL, meaning that you can share a link that will open the app in a certain state (a selection of person, date and/or letter).

### What's (seemingly) missing?

1. The persons are being fetched on component mount in the SelectPerson component. When the app is being published in a production version, I will see if I can add the list of persons to the client cache API. And then add a way to update that list.

2. The names of senders and receivers are being displayed in the letter list and in the letter component. The rendering of the individual letter can handle missing as well as multiple senders and receivers. The letter list ignores multiple persons and only lists the first of multiple senders and/or receivers. Getting that information into the letter list rows can only be done with an individual web service call for every individual row, so I am not going to implement that.

3. Drawers instead of everything flat down the page. A better, more app-like UI is being planned.
