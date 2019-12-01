# SimplePlayerPrefExtension

This is actually a really simple script. When using PlayerPrefs, at first we check if the key exists, if it doesn't we initialize with 0 (for float and int). It does the same exact thing and in one function call.

`m_highScore = PlayerPrefsExtended.LoadOrCreateKeyFloat(KeyHighScore);`

There is one more method which is 

`m_highScore = PlayerPrefsExtended.LoadOrCreateKeyInt(KeyHighScore);`

