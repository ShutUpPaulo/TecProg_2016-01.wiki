# Class  ShowUser

## Class Attributes

| Name                        | Type             | Description                                                                 | Default Value                                                            |
| ------ | ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| userEvaluatedId | String | Stores the identifier of the user who has your information shown and can be evaluated | |
| currentUserId | int | Stores the identifier of the user logged in | |

## Methods

### ShowUser

**Return type:** Constructor

**Arguments:** No arguments

**Description:** Constructor to instantiate a ShowUser object

### onCreateView

**Return type:** View - View of the ShowUser fragment

**Arguments:** 

LayoutInflater inflater - Object used to inflate any views in the fragment

ViewGroup container - If non-null, is the parent view that the fragment should be attached to

Bundle savedInstanceState - If non-null, this fragment is being re-constructed from a previous saved state as given here

**Description:** Overridden method that creates and returns the view hierarchy associated with the fragment

#### onCreateView Attributes

| Name                        | Type             | Description                                                                 | Default Value                                                            |
| ------ | ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| showUserView | View | Stores the view of the fragment obtained through the layout XML | |
| isUserLoggedIn | boolean | Stores the user login status, must be true if the user is logged in and false if the user is logged out  | |
| loginUtility | LoginUtility | Object that allows the access of the login utility methods  | |
