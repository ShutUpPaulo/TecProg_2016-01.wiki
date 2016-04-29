# Class  UserEvaluationDAO

## Class Attributes

No attributes  

## Methods

### UserEvaluationDAO

**Return type:** Constructor

**Arguments:** No arguments

**Description:** 

### evaluateUser

**Return type:** void

**Arguments:** UserEvaluation evaluation

**Description:** Method that saves or updates the user evaluation at database

#### evaluateUser attributes

| Name                        | Type             | Description                                                                 | Default Value                                                            |
| ------ | ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| userEvaluationInDataBase | JSONObject | Stores the result of the user evaluation search in database | |
| query | String | Stores the query to update or save the user evaluation in database | "INSERT INTO evaluate_user(grade, idUser, idUserEvaluated) VALUES (" + "\"" + evaluation.getUserRating() + "\"," + "\"" + evaluation.getIdUserLoggedIn() + "\"," + "\"" + evaluation.getIdUserEvaluated() + "\")" |

### searchUserEvaluation

**Return type:** JSONObject

**Arguments:** int userEvaluatedtId, int userId

**Description:** Method that search the evaluation of an user, given by another user

#### searchUserEvaluation attributes

| Name                        | Type             | Description                                                                 | Default Value                                                            |
| ------ | ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| QUERY | String | Stores the query to search an user evaluation in database | "SELECT * FROM evaluate_user WHERE idUser = \"" + userId + "\" AND idUserEvaluated = " + userEvaluatedtId |
