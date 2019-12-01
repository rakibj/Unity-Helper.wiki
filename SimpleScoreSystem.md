# SimpleScoreSystem

A simple score system which manipulate score value and saves, loads and updates highscore value
Works with float and int both. It uses PlayerPrefsExtension. It's not a Monobehaviour.
Initialize it anywhere 

`SimpleScoreSystem m_scoreSystem = new SimpleScoreSystem();`

## Methods
* m_scoreSystem.IncreaseScore(1)
* m_scoreSystem.IsHighScore()
* m_scoreSystem.SaveHighScore()
* m_scoreSystem.DecreaseScore(1)