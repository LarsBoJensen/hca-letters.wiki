## UI

The user must be able to browse the collection of letters. In order to filter the mass of items (currently 13,520 letters registered, of which 10,526 have a text), the user must be able to select:

- A **person (sender/receiver)**. Mandatory input field. A letter and any list of letters must have a sender or a receiver. It is not possible to select multiple persons at a time. The UI should be a filterable select element. Maybe I will use the code behind the fine select input controls at [https://jedwatson.github.io/react-select/](https://jedwatson.github.io/react-select/).
- **Date**: A complex input, because the date format has been hacked. To keep it short, year, month and day are three separate fields, and they are all optional. Read more in the [project wiki](https://github.com/LarsBoJensen/HCALetters/wiki/The-Data)
- **ID**. The letters have ID's, simple auto-incremented numbers from the database. The ID's have made it into references in written literature, so the app should have an input field, where users can enter a letter ID and require the letter.

## States

- The text the user has entered in order to filter the list of persons. Used by the PeopleSelect component.
- Selected person; state of the person select field. Used by the LetterList and the PersonSelect components.
- Year; state of the year input field. Used by the LetterList and the YearInput components.
- Month; state of the month input field. Used by the LetterList and the MonthInput components.
- Day; state of the day input field. Used by the LetterList and the DayInput components.
- Letter ID. Used by the LetterList, Letter and the IDInput components.

The common ancestor for all these states is the app itself; the HCALetterApp component.
