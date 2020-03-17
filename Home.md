User Stories / More Details: https://docs.google.com/spreadsheets/d/1iAeYKhwKj2MKtfRDK-YPPZfHYuDgmHjsVdDstPAD9uw/edit?usp=sharing

User Stories to be completed:
* 1 <> 11 <> 19 Issue#43 Save exam dates/deadlines v2.0.5
* 2 <> 4 Issue#40 Find flashcards by Subject v2.0
* 8 Issue#41 Determine subject scores v2.0
* 9 <> 14 <> 18 Issue#44 View past test history v2.0
* (tbc) 20 <> 17 Issue#42 Import cards v2.0-v3.0

**Overall v2.0 distribution**
* Alex 
  * New commands ( e.g. add s/bio q/qn a/ans, listsubject- list all subjects, etc --> refer to user stories) #41 #40
    * Update Parser
  * JUnit, EscException messages
* Jeremias
  * ScoreList #44 #41
    * list of past test scores 
    * getAvg() - average of all test scores
    * add() - add new test score
  * Quiz #41
    * keep track of number of correct answers
    * allow users to self mark if correct/wrong
    * Date reminders of upcoming dates (half v2.0) #43
  * UI #44
    * List scores by subject
  * JUnit, EscException messages
* Jeremy
  * SubjectList containing all subjects #40
    * add
    * delete
    * list
  * UI #40
    * List subjects
    * List cards by subject
    * Show updated list of cards post card deletion
    * Show updated list of subjects post subject deletion
  * JUnit, EscException messages
* Kezia
  * Overall merger (merge conflicts etc)
  * Update UI prints fancy (where needed)
  * Storage #41
    * SubjectList -> Subject -> Cards || -> Scores
    * Download other packs (v3.0)
  * JUnit, EscException messages

**v2.0 classes & packages**
- Quiz, UI, Storage, Card, CardList-->Subject, Parser {CommandParser, QuizParser, etc.}
- **NEW** SubjectList, ScoreList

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
