## Sample Feature Group
- Feature Name
    * Description
    * Possible Method
    * Code<>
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

## Game State Feature Group
- Inning
    *
    *
- Inning Top or Bottom (Binary)
    *
    *
- Handedness
    *
    *
-Number of Pitches Thrown
    *
    *
## Prior Probability Feature Group
- Home Team ()
    * Given a home team N what is the probability of throwing pitch type x
    * Pandas GroupBy
- Batting Team
- Count
- Batter
- Defense Formation 
## Support of the Prior Feature Group

## Batter Profile
## Previous Pitch
## Gradient Over Last 3 Pitches
