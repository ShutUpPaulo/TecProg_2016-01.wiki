# Class  ListEvents

## Class Attributes

| Name               | Type             | Description                                                                                                                             | Default Value |
| ------------------ | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------|---------------|
| listView              | ListView            | Object of ListView class used to show a list of data in the app |               |
| events| Vector <Event>         | Vector which keeps a list of the events created by the user logged in|               |


## Methods

### ListEvents

**Return type:** Constructor

**Arguments:**

**Description:** Required constructor to instantiate a fragment object

### onCreate

**Return type:** Constructor

**Arguments:** Bundle savedInstanteState

**Description:** Calls the parent onCreate to setup the activity view that contains this fragment

### onCreateView

**Return type:** View

**Arguments:** LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState

**Description:** Creates and returns the view hierarchy associated with the fragment

| Name               | Type             | Description                                                                                                                             | Default Value |
| ------------------ | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------|---------------|
| view| View         | Object of View that receives the Fragment view through the XML| |

### populateList

**Return type:** void

**Arguments:**

**Description:** Populates a ArrayList with the events created by the user logged in

| Name               | Type             | Description                                                                                                                             | Default Value |
| ------------------ | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------|---------------|
| view| View         | Object of View that receives the Fragment view through the XML| |
| view| View         | Object of View that receives the Fragment view through the XML| |
| view| View         | Object of View that receives the Fragment view through the XML| |
