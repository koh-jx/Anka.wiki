<h1>App and "Sprint" info</h1>

<h2> last updated 26/6/2022 10:38pm </h2>

<hr/>

<h3>General Flow </h2>


		EACH User has:
			- username, password, id
			- List of language packs (which contain list of decks)

		EACH language pack has
			- id
			- Masterlist of cards
			- Masterlist of notes
			- List of decks, which contain their own list of cards and notes
			- To Implement 'lazy' deletion
				- Enable deleting cards/notes from masterlist, but decks will still have the id
				- Only delete from the deck once its read (and gotten null)

		EACH deck has
			- id
			- List of cards
			- List of notes

		EACH Card has
			- id
			- Front/back title/description
                        - Front/Back CardFace Type (to display different formats)
                        - (KIV) #TimesIncorrect : #TimesTested ratio (For flashcard tests)


		EACH Note has
			- id
			- Title
                        - Contents


Each pack has 3 main pages: "My decks", "My Notes" and "My Cards"
- Notes and Cards show the masterlist of the notes/cards respectively.
- Decks show a list of decks
- Clicking a deck shows a list of cards/notes stored in the deck
- Enable searching/filtering etc

<br/>

- Notes/Cards/Decks can be deleted/added/edited wherever they are listed.
- Info of deletion in the masterlist has to be trickled down (up?) to the Decks, hence the lazy deletion implementation
- Cards/Notes can be added to multiple decks; the main rationale for not storing deck ids within cards/notes.


<hr/>

<h3> Sprint 3: </h3> 

- Connect edit, Delete deck endpoints
- Delete prompt => delete from deck or the entire card? Yes : deleteCardApi, No : deleteCardFromDeckApi
- Your cards + List of DeckIds to Card
	- When a deck is deleted, remove that deck id from the card
	- When the card is deleted, remove the card from all decks in the list
	- Edited no care
	- Add to deck is just adding to:
		- both the card and the deck
		- The user array
- Sidebar 
	- Temporary 'Test' button to load the deck into the Test component, 
	- Associated Notes
	- Save button?
- Notes
- Edit sidebar to cater to notes
- Your notes page



<h3> Sprint 4: </h3>

- Testing component
	- Test with x amount of cards
	- Use better algo than random?
- Dashboard
- New CardFace(s) (eg definitions, formulas and stuff)


<h3> Sprint 5-6: </h3>

- Create new Language Set
- Langauge Set endpoints
- Tutorial https://docs.react-joyride.com/


<h3> Sprint 6 and beyond: </h3>

- Profile view, viewing others' decks
	- Tracking profile statistics
- Better view on different devices (https://www.w3schools.com/css/css3_mediaqueries.asp)
- Anki import/export
- Creating a card allows for common languages keyboard options that are harder to type (Hanyupinyin, accented letters, etc)
