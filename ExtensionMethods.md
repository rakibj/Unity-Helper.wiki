# ExtensionMethods

This folder contains different classes which extends the native classes
For example consider the VectorExtensionMethods.cs class in this folder. There are many methods including this very simple method

`public static Vector3 WithX(this Vector3 v, float x) `

`{`

`	return new Vector3(x, v.y, v.z);`

`}`

Now if we have 

`using RakibUtils;  `

and if we want to modify the x position of any Vector3 we just call

`transform.position = transform.position.WithX(5);`

x value of transform will be set as 5. We can use various methods like this to make the workflow faster.

## Some important extension methods
* **List.Shuffle**: Shuffle the list in place using the Fisher-Yates method.
* **List.RandomItem**: Returns a random item from the list.
* **List.RemoveItem**: Returns a random item and removes it 
* Some Vector2, Vector3, String and Number extension methods. It's all in the relevant scripts* 