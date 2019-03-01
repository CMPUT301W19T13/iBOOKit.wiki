## Below is the use case of the "WOW" feature of our app.

| Name | User book recommendation |
| :---         |:---        |
| ID | 10.01.01 |
| Goals | Predict user choices and recommend books based on that|
| Trigger | The user clicks signup button and fill in account information |
| Pre-Condition | User doesn't have a account |
| Post-Condition | User is shown 5 recommended books based on the preferences and the user search history |
| Basic Flow | 1. User on sign up selects 0-3 preferred genre's (e.g. horror, thriller, sci-fi etc.). |
|            | 2. On the selected 0-3 categories which user selects system add points in the hash table for the respective categories and picks up the top 3 categories with the highest points to show in the recommended pages.|       
|            | 3. User input the keyword in search bar.|
|            | 4. System compares the keyword with the categories' name and if they match then add points to this category of recommendation.|
|            | 5. The user at any point can choose not to see recommendations from a particular genre .|
|            | 6.The system will remove the genre user choose not the see in the recommendation from the list and the next top most genre will be shown.|
|Alternate Flows | No alternate flows|
| Exceptions 1|If the user has a account |
|           1.1|User signs in|
|           1.2|System returns to step 2|
|            2| In case of more than 3 categories with high points up to 6 categories the program randomly picks any 3 of those categories and shows books from those categories| 
|            4 |If the weight values of at least 6 categories reach the threshold value then the weight value of these categories will be reset to a value slightly higher than the highest not-reach-threshold values.|  


