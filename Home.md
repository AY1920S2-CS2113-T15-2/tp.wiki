User Stories / More Details: https://docs.google.com/spreadsheets/d/1iAeYKhwKj2MKtfRDK-YPPZfHYuDgmHjsVdDstPAD9uw/edit?usp=sharing

User Stories to be completed:
* Issue#40 2 <> 4 Find flashcards by Subject v2.0
* Issue#41 8 Determine subject scores v2.0
* Issue#43 1 <> 11 <> 19 Save event dates/deadlines v2.0-v2.1
* Issue#44 9 <> 14 <> 18 View past test history v2.0

**Overall v2.0 distribution**
* Alex 
  * #40 #41 New commands ( e.g. add s/bio q/qn a/ans, listsubject- list all subjects, etc --> refer to user stories)
    * Update Parser
  * JUnit, EscException messages
* Jeremias
  * #41 #44 ScoreList
    * list of past test scores 
    * getAvg() - average of all test scores
    * add() - add new test score
  * #41 Quiz
    * keep track of number of correct answers
    * allow users to self mark if correct/wrong
  * #43 Events (v2.0-2.1)
    * Show list of events & variations of display
    * Add events
    * Delete events
  * #44 UI
    * List scores by subject
  * JUnit, EscException messages
* Jeremy
  * #40 SubjectList containing all subjects
    * add
    * delete
    * list
  * #40 UI
    * List subjects
    * List cards by subject
    * Show updated list of cards post card deletion
    * Show updated list of subjects post subject deletion
  * JUnit, EscException messages
* Kezia
  * Overall merger (merge conflicts etc)
  * Update UI to prints 'fancy-ly' (where needed)
  * #41 Storage
    * SubjectList -> Subject -> CardList -> Cards || -> Scores
  * #43 Ensure Storage compatibility with Event (v2.0-2.1)
    * * SubjectList -> Subject -> CardList -> Cards || ScoreList -> Scores || Event
  * JUnit, EscException messages

**v2.0 classes & packages**
- Quiz, UI, Storage, Card, CardList, Parser {CommandParser, QuizParser, etc.}
- **NEW** Subject, SubjectList, ScoreList
- Update structure of CardList to have additional Subject wrapper

**v2.1 classes**
- **NEW** Event
===============================================================

**Overall v1.0 distribution**
- Alex
	- Add / Delete card (Parser / CommandParser)
	- Update Card & CardList stubs
- Jeremias
	- Card & CardList
	- Quiz functions (RNG, retrieve / print q&a)
- Jeremy
	- List cards
	- UI
	- View, Help, Exit
- Kezia
	- Overall merger (merge conflicts etc)
	- General Main structure
	- Storage

**v1.0 classes & packages**
- Quiz, UI, Storage, Card, CardList, Parser {CommandParser, QuizParser}
- Parser
