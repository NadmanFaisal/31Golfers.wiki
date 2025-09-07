# MVP

## Functional Requirements

### Authorization and authentication

* The system shall allow users to sign in to the system [#9](https://github.com/NadmanFaisal/31Golfers/issues/9)
* The system shall allow users to log in to the system [#9](https://github.com/NadmanFaisal/31Golfers/issues/9)
* The system shall allow concurrent user usage [#9](https://github.com/NadmanFaisal/31Golfers/issues/9)
* The system shall keep the current user logged in [#9](https://github.com/NadmanFaisal/31Golfers/issues/9)

### Weather-Based Recommendations

* The system shall retrieve real-time weather data, including temperature, precipitation, thunderstorm alerts, and wind conditions. [#11](https://github.com/NadmanFaisal/31Golfers/issues/11)
* The system shall recommend how many holes can be played under current weather conditions.
  * As a golfer, I want to see how many holes I can play given the current weather, so I can plan my session. [#13](https://github.com/NadmanFaisal/31Golfers/issues/13)
* The system shall determine whether it is suitable to play an 18-hole golf game based on current weather conditions.
  * As a golfer, I want to see how long it will take to play 18-hole game, so I can schedule accordingly. [#13](https://github.com/NadmanFaisal/31Golfers/issues/13)
* The system shall determine whether it is suitable to play a player-selected hole number game based on current weather conditions.
  * As a golfer, I want to know how long it will take to play a certain number of holes in current conditions so I can schedule my time. [#15](https://github.com/NadmanFaisal/31Golfers/issues/15)
* The system shall calculate estimated playing time for a given number of holes based on current weather conditions using a dynamic rule-based model. [#15](https://github.com/NadmanFaisal/31Golfers/issues/15)

### Game Management

* The system shall allow users to start a new game session and select the number of holes to play.
  * As a golfer, I want to start a new game and select the number of holes I’ll play so I can begin tracking my score. [#15](https://github.com/NadmanFaisal/31Golfers/issues/15)
* The system shall track scores for each hole per player in the group.
  * As a golfer, I want to enter strokes per hole during the game so I can keep track of my performance. [#15](https://github.com/NadmanFaisal/31Golfers/issues/15)
* The system shall allow the user to view a summary of scores at the end of the game.
  * As a golfer, I want to view the total score after the round, so I can review how I and my group did.

### Player Management

* The system shall allow users to create and manage NPC (non-playable character) players to include in the game.
  * As a golfer, I want to create a simple player to indicate my friends in my group so I can track scores for everyone.
* The system shall track and display scores for both real and NPC players during and after games.
  * As a golfer, I want to view all players’ scores during the round so I can see how everyone is doing.

### Game History

* The system shall allow the user to browse or search past games.
  * As a golfer, I want to see a history of my past games so I can compare my performance.
