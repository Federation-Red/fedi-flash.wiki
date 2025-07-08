This document and the attached diagram show a simplified architecture for the fedi-flash flagship instance. 

![fediflash-arch-simple](https://github.com/user-attachments/assets/5af17dfe-2cd1-4799-9bb2-f6ee8238cd2e)

A user can access flashcards from the backend service without an account as a guest, but in order to create, edit, or store data about a flashcard set (e.g. "staring" individual flashcards for further study) they must have an account with the instance. 
A user can export some representation of a flashcard set onto their local storage so they can "save" flashcards in case of permanent instance failure, or potential offline frontends. 