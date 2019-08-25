Welcome to the RC-v1.1--Data-Cleaning-and-Feature-Engineering wiki!

# Feature Engineering

## Previous Studies
### Predicting the Next Pitch: Ganeshapillai & Guttag, MIT Computer Science
The Authors' position the problem as binary classification for different pitch types. The example used is fastball
#### The authors break the feature matrix into 7 groups
- Game Performance
    * Balls
    * Strikes
    * Outs 
    * Score Differential
    * Bases Loaded
- Game State
    * Inning
    * Handedness (Pitcher Batter Same (Y/N))
    * Number of Pitches Thrown
- Prior Probability
    * Home Team
    * Batting team
    * Count
    * Batter
    * Defence Formation
- Support of The Priors
    * Home Team
    * Batting team
    * Count
    * Batter
    * Defence Formation
- Batter Profile
    * Slugging percentage
    * Runs
    * For Each Pitch Class 
        * Runs
        * Slugging Percentage 
- Previous Pitch
    * Pitch Type
    * Pitch Result
    * Velocity
    * Vertical Zone
    * Horizontal Zone
- Gradient Over Last 3 Pitches
    * Velocity
    * Vertical Zone
    * Horizontal Zone
#### Top 12 Predictors
- Pitcher Batter Prior
- Shrunk Pitcher Batter Prior
- Pitcher Count Prior
- Shrunk Pitcher Count Prior
- Previous Pitch Velocity
- Velocity Gradient
- Previous Pitch Type
- Inning
- Outs
- Score Difference
- Bases Occupied 

### Using Multi-Class Classification Methods to Predict Baseball Pitch Types: Glenn Sidle and Hien Tran, NCSU Applied Mathematics
The Authors' use 7 pitch categories for a multiple classification problem 
#### Features
- Inning 
- Top or Bottom 
- Outs 
- Order Position 
- Total At-Bat 
- Score Spread 
- Time of Day 
- Batter Handedness 
- Strikes 
- Balls 
- On Base 
- Base Score 
- Previous At-Bat Result 
- Previous Pitch Result 
- Previous Pitch Type 
- Previous Pitch Location 
- Pitch Number 
- Previous Pitch Speed, Break Angle, 
- Break Length, Break Height Previous 5 Pitch Tendency 
- Previous 10 Pitch Tendency 
- Previous 20 Pitch Tendency 
- Previous 5 Pitch Strike Tendency 
- Previous 10 Pitch Strike Tendency 
- Previous 20 Pitch Strike Tendency 
- Pitcher Historical Tendency 
- Pitcher Tendency vs. Batter 
- Batter Strike Tendency 
- Batter In-Play Tendency 
- Batter Ball Tendency
#### Top Predictors
- Pitch Number 1
- Strikes 2
- Balls 3
- Previous Pitch Type 4
- Previous Pitch Stats 5
- Total At-Bat 6
- Batter Handedness 7
- Previous Pitch Location 8
- Batter Ball Tendency 9
- Previous Pitch Result 10
- Previous 5 Pitch Strikes 11
- Batter In-Play Tendency 12
- Previous 5 Pitch Tendency 13
- Previous 20 Pitch Tendency 14
- Previous 10 Pitch Strikes 15
- Inning 16
- Previous 10 Pitch Tendency 17
- Order Position 18
- Base Score 19
- Previous 20 Pitch Strikes 20
- Score Spread 21
- Batter Strike Tendency 22
- Pitcher Tendency vs. Batter 23
- Previous At-Bat Result 24
- Time of Day 25
- Pitcher Historical Tendency 26
- Outs 27
- On Base 28
- Top or Bottom 29
