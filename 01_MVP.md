## General Description

* make each quiz with 50 random questions out of questions pool
* count correct answers out of the 50 to give statistics in screen 3 (e.g. "37/50 correct answers")
* one can only go forward (click on arrow forward) when answer is given (this assures that user hits screen 3 with statistics only if all questions have been answered)
* one can always go backwards to look at previous questions + answers until question #1
* for MVP ignore everything on the pictures that are not mentioned or described in this wiki (therefore called "almost screen x")

## User Interaction

### Screen 1: 4 (3) buttons + logo

* button 1: "start" starts a new quiz with 50 random questions out of question pool
* button 2: "resume" resumes a started quiz (goes to screen 2 of last unanswered question)
* button 3: "about" shows short text about the app, the idea and about us (screen 1.1)
* (button 4: "exit" exits quiz)
* almost screen 1: 

[[https://github.com/QuizzDev/quizz-management/blob/master/almost%20screen%201.png]]

### Screen 2: question + 4 answer possibilities + arrow going forward + arrow going backwards + menu button

* show question above and the 4 related answers below as buttons
* show question number inside single quiz (e.g. 31/50) for the 31st question of the 50 total question
* show arrows going one questions back or one question forward at bottom of screen
* show menu button at the bottom between the arrows -> going back to screen 1
* click on 1 answer button selects this answer possibility
* almost screen 2: 

[[https://github.com/QuizzDev/quizz-management/blob/master/almost%20screen%202.png]]    

* check if a given answer to questions is correct  
if yes: show green (screen 2.1), almost screen 2.1: 

[[https://github.com/QuizzDev/quizz-management/blob/master/almost%20screen%202.1.png]] 
   
if no: show red    (screen 2.2), almost screen 2.2: 

[[https://github.com/QuizzDev/quizz-management/blob/master/almost%20screen%202.2.png]]    


### Screen 3: statistics

* e.g. "37/50 correct answers"
* show menu button at the bottom -> going back to screen 1
