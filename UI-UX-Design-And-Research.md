### Evaluation of existing platforms

This section will concern itself with the functionality of the flashcard platform quizlet.
It will give an overview of the key features we should implement

- Home tab displays users most recently (viewed? created?) flashcard sets
- Number of other fetaures than flashcards that will not be focussed on
- Library tab to view ones created and saved flashcard sets
    - Default view is all flashcard sets in most recently accessed order
    - Folders subtab in which to categorise sets
- Creation "plus" button in top right
    - Can create flashcard set or folder
- Ability to create a flashcard set via text upload (uses ai, previously used a defined format for the text file)
- Ability to create a flashcard set via a UI
    - Ability to title flashcard set
    - Ability to add set description
    - Graphically displays a number of empty flashcards with "term" and "definition" fields for each side of the flashcard
    - Defaults to assuming usage of quizlet for language learning so gives language prompt for each side
        - Also used for text to speech
    - Ability to attach an image to the flashcard (only on one side?)
    - Ability to add new cards and delete existing cards
    - Button to finalise creation of a set
- Ability to view flashcard set
    - Displays one flashcard at a time
    - Clicking on flashcard flips the card
    - "Star" button allows user to save certain flashcards theyre struggling on
    - Option for only starred flashcards to be shown
    - Arrow buttons allowing user to advance and retreat through flashcards, place in set is numbered
    - Ability to shuffle flashcards into random order for study
    - Several different game modes beyond standard flascard mode (We wont be implementing this)
- Ability to search for flashcard sets
    - Search bar at top of website searchs all public sets
    - Sets with matching names are listed with a preview of the set shown on the right.
    - Ability to filter by a number of fields, such as number of cards or by user type

### User stories

1. I want to be able to search for sets of flashcards from other users and view them
2. I want to be able to view each flashcard in turn, with the question side displayed first, and the answer side displayed by tapping the flashcard
3. I want to be able to move through the set of flashcards when i have finished looking at one
4. I want to be able to randomise the order of the flashcards
5. I want to be able to mark cards for further study
6. I want to be able to isolate marked cards and only study them
7. I want to be able to save other users flashcard sets for later, so that i dont have to search for them again
8. I want to be able to create folders to categorise sets with
9. I want to be able to create my own sets of flashcards
10. I want to be able to create a set of flashcards via text upload in some format
11. I want to be able to save a set of flashcards to my computer in some format
12. I want to be able to create a set of flashcards in the web app
13. I want to be able to title my set
14. I want to be able to give a description to my set
15. I want to be able to add an arbitrary number of cards to my set 
16. I want to be able to update both question and answer for my cards independently
17. I want to be able to attach images to both question and answer for my cards

### Wireframes

## Home menu

![fedi-flash-home-menu](https://github.com/user-attachments/assets/3b82e2d2-f2e2-4b39-a652-3ec7019da5ad)

## My Flashcards menu

<img width="901" height="451" alt="fedi-flash-flashcard-menu drawio" src="https://github.com/user-attachments/assets/ae355caa-980c-43c7-a645-a6b3294acda5" />

## Set Creation Menu

<img width="901" height="451" alt="fedi-flash-flashcard-creation-menu drawio" src="https://github.com/user-attachments/assets/90110532-39b7-4297-a212-a985746cd7aa" />

## Set View Screen

<img width="911" height="551" alt="fedi-flash-flashcard-set-viewing-screen drawio" src="https://github.com/user-attachments/assets/9541effe-07d8-4457-8bea-c811b2a93d8f" />

## Search Screen

<img width="801" height="451" alt="fedi-flash-search-screen drawio" src="https://github.com/user-attachments/assets/2c95e19d-a9ec-4fad-a1d4-85d62339a10d" />
