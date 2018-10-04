### CSEE5590/CS5590 APS
### Programing for Web/Cloud/Mobile Applications Lab

### Lab Assignment-II

### TIC TAC TOE GAME
### &
### VIDEO SEARCH APPLICATION 


### SAICHARAN KOTTAPALLI
### Class ID: 12            

















# Introduction
## Task 1: Creating a Tic Tac Toe application in Angular js
Tic Tac Toe is a board game in which there are two players either playing with ‘X’ or ‘O’, in a square 3*3 or greater board. The is designed in which whenever a complete row is cleared either in a row format, column format or diagonally, the corresponding  player wins the game, and if no row is completed on finishing the entire board, then it leads to a draw.
## Task 2: Creating a Video Search Application:
This is an application in which a keyword is entered in a search box, and relevant videos are displayed based on the keyword or snippet which are readily available on the YouTube API.

# Description of Work
## Task 1: In the Tic Tac Toe application I have a input text box that takes the board size, I have limited the board size to 3 and 4, Inside the script.js file the necessary flags are set accordingly, i.e. the row count, column count, and the diagonal count are set to zero.
As the game starts with player X, and he presses an event inside the box, the event is captured by angular. Event object and the corresponding row count, column count, or diagonal count is incremented. If the player O obstructs the row entered by X, then the row count is decremented. Whenever the row count/ column count/ diagonal count reaches 3, then the player wins.
The New game button can be pressed at any moment to start a fresh game, which just calls the function to return to the initial stage.
Technologies Used:
•	HTML
•	CSS for constructing the square board
•	Bootstrap for text fields
•	Angular JS script for the game functionality

## Task 2: In the video search application, I have used the help of YouTube API, firstly I went on to get an API key from the Google developers console, and registered for a YouTube API v3, and fetched an API key.
YouTube API showed a clear description of how to import the API data in its developer website. The same have been imported into my angular js script.
I have used an ng-model for the search box using Bootstrap, and this search box is a key to the API result end tag. On successful hitting the API, the resultant json data can be used appropriately into the html body.

## Technologies Used:
•	HTML 
•	Bootstrap for responsive web design
•	Google Developer Console for YouTube API key
•	Angular JS for script functionality

# Application Contents

## Task 1:
For loop for setting the board size. Based on the User Input.
The move function is the event of the Angular which captures the mouse event and increments the count of the flags accordingly.
 

Screenshot of the Anguar JS code for setting the fag of Row count, Column Count, Diagonal Count to ‘0’.
![](https://github.com/charankottapalliCK/Web_CS559_ICP/blob/master/Lab_Assignment_2/documentation/tictactoe_angular1.JPG)


HTML body for input fields, and response of the angular js script inside the ng-app and ng-controller.
![](https://github.com/charankottapalliCK/Web_CS559_ICP/blob/master/Lab_Assignment_2/documentation/tictactoe_anguar2.JPG)

![](https://github.com/charankottapalliCK/Web_CS559_ICP/blob/master/Lab_Assignment_2/documentation/tictactoe_body.JPG)

## Screenshot of the Resulting Game in a Web Page.
![]( https://github.com/charankottapalliCK/Web_CS559_ICP/blob/master/Lab_Assignment_2/documentation/tictactoe_game_screenshot.JPG)


## Task 2:
### ## HTML body for the fetching the JSON data, which is fetched in the ‘data’ variable.
### ## Corresponding bootstrap, for creating panels, badges which indicate the YouTube link and the video channel name.

![](https://github.com/charankottapalliCK/Web_CS559_ICP/blob/master/Lab_Assignment_2/documentation/youtubeAPI_body.JPG)

### ## API request from Angular Page You can see the API key been hidden:
### ## The data is fetched into the $scope
![](https://github.com/charankottapalliCK/Web_CS559_ICP/blob/master/Lab_Assignment_2/documentation/youtubeAPI_api_fetch.JPG)


## Final resultant Output Screen:
![](https://github.com/charankottapalliCK/Web_CS559_ICP/blob/master/Lab_Assignment_2/documentation/youtubeAPI_screenshot.JPG)
 

# Conclusion:
There can be many more changes made to the application in terms of CSS styling and more events functionality to be included as well. In the Tic Tac Toe game the size of the board game can be implemented to more than 4 players, with more screen alerts and player restriction.
The Video Search application can be further modified with inclusion of fetching the YouTube video created, his followers and the details of the video. The video can be made to played inside my application by the use of Media Queries. 
