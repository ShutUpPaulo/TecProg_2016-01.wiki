# Class  EventCategoryDAO

## Class Attributes

No attributes  

## Methods

### EventCategoryDAO

**Return type:** Constructor

**Arguments:** Activity currentActivity

**Description:** 

### searchCategoriesByEventId

**Return type:** JSONObject

**Arguments:** int idEvent

**Description:** Method that searches the event categories through his id 

#### searchCategoriesByEventId attributes

| Name                        | Type             | Description                                                                 | Default Value                                                            |
| ------ | ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| QUERY | String | Stores the query to search the categories of a given event in database | "SELECT idCategory FROM event_category WHERE idEvent = " + idEvent |