## Sample Feature Group
- Feature Name
    * Description
    * Possible Method
- Feature Name
    * Description
    * Possible Method


## Game Performance Feature Group
- Balls
    * The cumulative sum of called balls up to that point in a game
    * Iterate through a DataFrame and calculate a cumulative summation for each unique game id
- Strikes
    * The cumulative sum of called strikes up to that point in a game
    * Iterate through a DataFrame and calculate a cumulative summation for each unique game id
- Pitch Number
    * The cumulative sum of pitches thrown up to that point in a game
    * Iterate through a DataFrame and calculate a cumulative summation for each unique game id
- Score Differential
    * The absolute value of the difference in score between the home team and away team at that point in a game
    * Calculate based on the raw score features 
- Bases Loaded (Y/N)
    * Binary value representing whether the bases are loaded at that point in a game
    * Calculate based on the raw on_1b, on_2b, on_3b features 
- Runner on 3rd (Y/N)
    * Binary value representing whether there is a runner on 3rd base at that point in a game
    * Calculate based on the raw on_3b feature

## Game State
- 
    *
    *
