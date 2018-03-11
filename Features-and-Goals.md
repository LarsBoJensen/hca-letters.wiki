## Goals

- The coding style shall become uniform.

- In some cases, I should probably add another nesting level to the component tree. In others, I might flatten the tree. I have learned along the way, and there are more than one way to manage and pass states and properties. I will consider what is best practice. The structure should be scalable and easy to understand.

- I might add [Redux](https://redux.js.org/) to the project in order to handle app states. I have managed states and the passing of states with other means until now. I wanted to learn state handling without some large library. After all, the app is relatively simple. It should be possible to cope without too much magic. A combination of [React Router](https://github.com/ReactTraining/react-router) and [React Refetch](https://github.com/heroku/react-refetch) lets the app reload data from the web service and even lets state be mirrored in the URL. Having an URL is a very cool feature of web pages, and this is a web app, not a native app to be installed via an app store.

- The app should have tests, and the individual components should have tests.

- The components should not have undeclared dependencies. I am referring to CSS. All the components are using one global stylesheet that is referenced in the app component. I should most probably be using [CSS modules](https://github.com/css-modules/css-modules).

## Feats and flops of release 1.1.0

The app has in its first release (1.1.0) most of the planned basic functionality:

- You can select a person or enter a date to get a list of letters. If you click a letter in such a list, the letter opens. It stays there, until you select another letter.
- If you happen to know the ID of a letter, you may enter it, hit a button and get that letter.
- The state of the app is pushed into the URL without reloading the page, using the HTML5 history API.

### What's missing?

1. The fields are all native HTML5 input elements. It's all working, but with almost 2,000 persons in the select field, you would want to be able to enter text in the field and filter the options down to the person, you are looking for. I plan to implement the [React Select component](https://github.com/JedWatson/react-select) to achieve that.

2. It would also make sense to replace the number type input fields for year, month, and day with select fields. In the first version of the app the fields have a minimum value of 0. I did that in order to be able to pass `0` values to the letter list fetcher, because `00` means unknown or undefined value, be it year, month, or day. `0000-00-00` gets a list of undated letters. `0000-01-01` gets a list of letters with the date 1 January, year unknown. It makes no sense, though, that you can enter `1000`. Obviously, there are no letters from before Andersen's birth in 1805. The oldest letter in the database (checked on 8 March 2018) is [from 1807, from Hans Christian's mother to the mayor and chief of police of Andersen's home town, Odense](http://andersen.sdu.dk/brevbase/brev.html?bid=22883). And, what's more, an important feature is missing; wildcard values (for month and day; there must at least be a year). Calling the web service with wildcard month and/or day is done by not supplying any value at all. For example, `1850` is a valid date input and returns all letters from 1850. The month select field should contain the months 1-12 plus two options, 'none' and 'unknown'. The day select field must offer the same options; the days 1-31, 'unknown' and the option to not select anything.

3. The ID input field is working fine, but hitting Enter should activate the button.

4. The persons are stored in a file in the app. They should of course be fetched via the web service. It would be cool to let the service worker store the persons in the browser's cache API, so that they must not be fetched every time you open the app. And it would then be necessary to provide functionality for updating that data.

4. The letter list indicates that it is scrollable with a fadeout created with CSS. That looks okay when there are at least three letters  in the list, but it only makes sense when there are more than five, because the max height of the list equals 5 letters in desktop view. On mobile phones it makes sense from three letters and up. I will reconsider the solution.

5. Individual letters are displayed when loading the app with the letter ID in the URL parameters (`letter`{letter ID}). The same should be happening with persons and date parameters. I want to add that functionality, so that you may share states by sharing the URL, just like you would a good old regular web page.

6. The names of senders and receivers are being displayed in the letter list and in the letter component. The rendering of the individual letter can handle missing as well as multiple senders and receivers. The letter list ignores multiple persons and only lists the first of multiple senders and/or receivers. It is not a very important feature, as it does not influence the filtering itself. If a person is registered as sender or receiver of a letter, the letter will be listed when someone selects that person with the person selector. And all senders and receivers of a letter will be displayed when you open a letter. In the letter list, however, a letter may appear to not have a selected person as sender or receiver. Listing them all is a bit much in a table row. A visual indicator that signals multiple persons would be a viable solution.

7. One feature that was among the planned features in the first release is completely missing. You cannot get more information about a person that is listed as sender or receiver. There is no link, no pop-up or click function. The feature calls for another feature that I would like to add and that concerns the layout: I would like to display some elements as animated layovers instead of just displaying everything down the page.
