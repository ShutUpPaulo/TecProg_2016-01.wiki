## Attributes by class

### DAO Classes

* RecommendEvent

| Name      | Type             | Description                                                      | Default Value |
| --------  | ---------------- | ---------------------------------------------------------------- | ------------- |
| listView  | ListView         | ListView that shows the list of recommended events for the user  |               |
| events    | ArrayList<Event> | Stores the events that have to be shown on the ListView          |               |
| eventData | JSONObject       | Stores the events that have to be shown on the ListView          |               |
| idUser    | int              | Stores the id of the user who is logged in                       |               |


* EventRecommendationDAO

| Name      | Type             | Description                                                | Default Value |
| --------  | ---------------- | ---------------------------------------------------------- | ------------- |
| QUERY     | String           | Stores the query which decides what events will be listed  |               |


* EventEvaluationDAO

| Name           | Type             | Description                                                          | Default Value |
| -------------- | ---------------- | -------------------------------------------------------------------- | ------------- |
| QUERY          | String           | Stores the query of insertion and update on the table evaluate_event |               |
| QUERY          | String           | Stores the query of search event by id on the table evaluate_event   |               |
| findEvaluation | JSONObject       | Stores the event evaluations                                         |               |

### Controller Classes

* EditEventFragment

| Name           | Type             | Description                                                          | Default Value |
| -------------- | ---------------- | -------------------------------------------------------------------- | ------------- |
| idEvent          | int           | Stores the id of the event to be updated |               |
| SUCCESFULL_UPDATE_MESSAGE          | String           | Stores the successfull message for event update    | "Evento alterado com sucesso :)"              |
| latitude | String       | Stores the latitude of the event to be updated                                         |               
| longitude | String       | Stores the longitude of the event to be updated  |               
| categories | Vector<String>       | Stores the categories of the event to be updated                                |  
| showCheckBox     | CheckBox      | CheckBox that represent the show event category         |
| expositionCheckBox  | CheckBox             |  CheckBox that represent the exposition event category |
| cinemaCheckBox  | CheckBox       |  CheckBox that represents the cinema event category   |
| museumCheckBox  | CheckBox       |  CheckBox that represents the museum event category    |
| theaterCheckBox | CheckBox       |  CheckBox that represents the theater event category    |
| educationCheckBox  | CheckBox             |  CheckBox that represents the education event category |
| othersCheckBox  | CheckBox       |  CheckBox that represents the "others" event category   |
| sportsCheckBox  | CheckBox       |  CheckBox that represents the sports event category    |
| partyCheckBox | CheckBox       |  CheckBox that represents the party event category    |
| nameField  | EditText       |  EditText that represents the event name field   |
| dateField  | EditText       |  EditText that represents the event date field    |
| hourField | EditText       |  EditText that represents the event hour field    |
| descriptionField  | EditText             |  EditText that represents the event description field |
| addressField  | EditText       |  EditText that represents the event address field   |
|priceDecimalField  | EditText       |  EditText that represents the decimal part of the event price field    |
| priceRealField | EditText       |  EditText that represents real part of the event price field    |

* EditOrRemoveFragment

| Name      | Type             | Description                                             | Default Value |
| --------  | ---------------- | ------------------------------------------------------- | ------------- |
| event  | Event         | Object of Event class           |               |
|eventCategoriesText| TextView   | TextView that shows the event categories           ||
| eventPriceText | TextView       | TextView that shows the event price |               |
| showEvent    | ShowEvent              | Object of ShowEvent class              |               |             

### Model Classes

* UserEvaluation

| Name                  | Type             | Description                                             | Default Value |
| --------------------  | ---------------- | ------------------------------------------------------- | ------------- |
| rating                | Float            | Stores the user's rating                                |               |
| userId                | Integer          | Stores the user's ID                                    |               |
| userEvaluatedId       | Integer          | Stores the user's ID evaluated                          |               |
| EVALUATION_IS_INVALID | String           | Stores a message about an invalid evaluation            | "Hey, a avaliação deve estar entre 0 e 5" |
| USER_ID_IS_INVALID    | String           | Stores a message of invalid user's ID                   | "O identificador do usuário é inválido" |
|USER_EVALUATED_ID_IS_INVALID | String     | Stores a message about invalid evaluation of user's ID  | "O identificador do usuário avaliado é inválido" |

### Methods by class

* RecommendEvent

| Name           | Return type      | Arguments |
| -------------- | ---------------- | --------- |
| RecommendEvent | Constructor      |           |
| onCreateView   | View             |LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState|
| fillList       | void             |           |
| onItemClick    | void             |AdapterView<?> parent, View view, int position, long id|


* EventRecommendationDAO

| Name                   | Return type      | Arguments         |
| ---------------------- | ---------------- | ----------------- |
| EventRecommendationDAO | Constructor      | Activity activity |
| recommendEvents        | JSONObject       | int idUser        |


* EventEvaluationDAO

| Name                   | Return type      | Arguments                  |
| ---------------------- | ---------------- | -------------------------- |
| EventEvaluationDAO     | Constructor      |                            |
| EventEvaluationDAO     | Constructor      | Activity activity          |
| evaluateEvent          | void             | EventEvaluation evaluation |
| searchEventEvaluation  | JSONObject       | int eventId, int userId    |

* EditEventFragment

| Name                   | Return type      | Arguments                  |
| ---------------------- | ---------------- | -------------------------- |
| EditEventFragment  | Constructor        |     |
| onCreateView           | View         |LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState                            |
| updateEventOnDataBase     | void      | Event event          |
| updateEvent          | void             |  |
| addEventCategories  | void       | View view    |
| onClick  | void       | View view    |
| addCheckBoxListeners  | void       | View view    |
| onActivityResult  | void       | int requestCode, int resultCode, Intent data    |


* EditOrRemoveFragment

| Name                   | Return type      | Arguments                  |
| ---------------------- | ---------------- | -------------------------- |
| EditOrRemoveFragment     | Constructor      |                            |
| onCreateView     | View      ||LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState                            |
| onClick          | void             |  View view |

| Name                   | Return type      | Arguments                          |
| ---------------------- | ---------------- | ---------------------------------- |
| UserEvaluation         | Cosntructor      |                                    |
| getRating              | Float            | rating, userId, userEvaluationId   |
| setRating              | Float            |                                    |
| getUserId              | Integer          |                                    |
| setUserId              | Integer          | userId                             |
| getUserEvaluatedId     | Integer          |                                    |

