### Functions

## status 
- Parameters: escaping closure that is called after the function it is passed to returns
- Return Value: None

This function fetches the information about the opening/closing times of all the eateries (as specified in the `PlaceInfo` definition, and then sets the `region` and `isClosed` properties of this eateries corresponding `Place` instance in System.places based on this fetched data.