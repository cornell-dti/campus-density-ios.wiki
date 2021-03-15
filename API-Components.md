## Enums

### API Error

APIErrors enumerates the possible errors that could arise when processing the response data. There are two cases for the same. `decodeError` Used when the `data` attribute from the `DataResponse` instance could not be decoded by the JSONDecoder and `noData` Used when the `data` attribute from the `DataResponse` instance is `null`.

### Region

Region enumerates the different parts of campus where the dining halls are located.

## Structs

##Place Name

PlaceName contains information about an eatery's Display Name, and the Eatery ID. The `display name` is the name of the eatery on the view controllers and the `id` is the identifier of the eatery in the Firebase Database. 

## Functions

### status 
- Parameters: escaping closure that is called after the function it is passed to returns
- Return Value: None

This function fetches the information about the opening/closing times of all the eateries (as specified in the `PlaceInfo` definition, and then sets the `region` and `isClosed` properties of this eateries corresponding `Place` instance in System.places based on this fetched data.