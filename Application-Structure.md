## Overview
The two main view controllers of the app are as follows:
- [`PlacesViewController`](../tree/master/Campus%20Density/Controllers/PlacesViewController.swift) (and [`PlacesViewController+Extension`](../tree/master/Campus%20Density/Controllers/PlacesViewController+Extension.swift))
  - Main page listing all dining locations and quick glance information (density, wait time)
  - Searchable, filterable
  - COVID-era dining policy cell
  - Each location is a tappable card leading to the detail view controller
- [`PlaceDetailViewController`](../tree/master/Campus%20Density/Controllers/PlaceDetailViewController.swift) (and [`PlacesDetailViewController+Extension`](../tree/master/Campus%20Density/Controllers/PlaceDetailViewController+Extension.swift))
  - More detailed view for a single dining location
  - Availability/density and wait time information
  - Day selector chips for the following:
  - Historical busyness histogram (per-day, removed)
  - Menus (multiple meals per-day, with open hours)

Other notable classes that make the app function:
- [`AppDelegate`](../tree/master/Campus%20Density/AppDelegate.swift): Start point for the app and where the navigation controller is set up.
- [`API`](../tree/master/Campus%20Density/API.swift): Static class that handles making API requests. Structs needed for decoding responses are also present in this file.
- [`Utils`](../tree/master/Campus%20Density/Utils.swift): A (small) collection of utility functions.
- [`System`](../tree/master/Campus%20Density/System.swift): Static struct handling authentication variables and data list of places.

In addition, there are extensions to several standard classes. For UIColor and UIFont, these provide constants to standardize styling. However, please be aware that though the names are standardized their application isn't (at the time of writing). Their names can also be misleading as `UIColor.grayishBrown` is #4A4A4A, which is neutral gray, i.e. no brown at all.

## Folders
Here is a brief overview of the various folders included in the iOS codebase. :
* [`Dining Models`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/DiningModels): This is where we make the models for our dining cells. Each model class takes in some immutable data about the dining cell is it associated with and extends a ListDiffable which allows it to calculate the difference between the updated collection view cell and the original cell whenever a change is made to the dining cell. For example: The [`LogoModel`](https://github.com/cornell-dti/campus-density-ios/blob/master/Campus%20Density/DiningModels/LogoModel.swift) takes in immutable data such as the length of the logo and the link that clicking on it leads to and sends the model to its associated section controller. 
* [`Section Controllers`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/SectionControllers): The section controllers take in a model and use the data embedded in the model to configure a dining cell. The iOS code is structured such that all the different sections of the application such as the menus, the feedback forms and the policy cells are all wrapped in the section controllers and models.
* [`Dining Cells`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/DiningCells) are the cells that display all of the dining data to the users on the frontend. The configure function in the various dining cell classes updates the data whenever there are changes on the backend or when the user interacts with the various components on the interface. 
* [`Views`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/Views): This folder contains reusable UIViews which can be instantiated and used to display fixed content such as loading bars and spinners or activity indicators. The animation functions within the view classes also allow certain properties of the views to be animated to create more elegant and sophisticated displays. 
* [`Gym Models`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/GymModels) , [`Gym Section Controllers`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/GymSectionControllers) and [`Gym Cells`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/GymCells) include the classes that are associated with gym data to represent the wait times and availability at various facilities across the campus. This has not yet been incorporated into the native application. 
* [`Controllers`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/Controllers): This folder contains the main view controllers that manages the app's interface and coordinates with the various objects which update the list adapter. 
* [`Feedback Questions`](https://github.com/cornell-dti/campus-density-ios/tree/master/Campus%20Density/FeedbackQuestions): This folder contains the various questions that users are presented with when they click on the feedback form on the dining pages to communicate how accurate the data on wait times and crowdedness is. 

## Important Note: IGListKit
This app was made using [IGListKit](https://instagram.github.io/IGListKit/), a UICollectionView framework for building fast and flexible lists. Though this may have been a reasonable design decision in the early stages of the app, as Flux expanded in scope and features, having the core of each primary view controller centered around the framework proved difficult. Most components only need to appear a single time in each collection, creating a highly heterogeneous list instead of a homogeneous collection of the same component types used many times. As such, there are additional considerations to working on Flux iOS. For example, adding a new "section" (not modifying an existing cell) requires making a SectionController, a Model, and a Cell to be in line with existing code. This may seem excessive for things as simple as a last updated label. Editing layout in directions other than up/down order can be complicated as well, as only one cell/section can occupy a row.

### Working with IGListKit [A pseudo-tutorial]
To best learn the use of IGListKit, go through the codebase for plenty of examples. Also, try to work through this short exercise that hopefully acquaints you to IGListKit (I'm purposely leaving out code snippets because there's plenty of code references in the codebase, so you'll learn the best if you try to figure out this stuff for yourself). 

Let's say you want to create a new UI component `HelloBox`. How do you go about it? For our sake, let's assume we're recreating a simple view with a clickable button that logs an arbitrary string when you click it.

The first step is to create a model (call this `HelloBoxModel`) for your component, in the `*Models` directory. In this instance, that directory is `DiningModels`. A model file is structured as a combination of 2 things - one is the definition of the class, and then an extension that allows the model to be diff'd by IGListKit. The class definition will have all the necessary attributes for the component. Since this is a simple component, we don't need to contain too much information in the model. In this case, you only need to pass in the string you need to log. So declare a `var` in the class definition for storing this string. Now, you also need to declare an _identifier_. This identifier basically tells IGListKit what model you're working with, and if IGListKit needs to update the model to reflect new information. To declare this identifier, simply write the line `let identifier = UUID().uuidString` in the class definition. Lastly, declare the initializer to pass the value to the string var you initialized right now. This completes your basic class definition. Next, extend this class with the `ListDiffable` interface. This requires you to declare two functions (`func diffIdentifier() -> NSObjectProtocol` and `func isEqual(toDiffableObject object: ListDiffable?) -> Bool)`. The first one simply returns the identifier for this model, which in our case is the `identifier` variable. The identifier can be more complicated for more complex components, but we don't need to do that right now. The next function `isEqual` simply checks if the current model instance is the same as the `object` parameter. Look at how other models have been initialized in the `DiningModels` directory to get an idea of how to implement this function. This shouldn't be too hard. 

Congrats! You've created your first model. The next step is to write the UI code! Create a new file in `DiningCells` (say, `HelloBoxCell.swift`). In this, declare a class `HelloBoxCell` that is a subclass of `UICollectionViewCell`. This part should not be new to you if you're an iOS developer - you have your overridden initializer (which can create and add the subviews like the button, images and the background), `setupConstraints` to position the components, and lastly, a `configure` function that takes in the arguments to add information to the component. In this example, `configure` can take in a `string` parameter, representing the string you want to log when the button is clicked. So you have a model which has the string, and the configure function that also has a string argument. Figure out how to get the button to print out this string that you pass in to the configure function. Nothing fancy here. Hint: create a new class attribute for the string if you need to. This is a simple enough example, so you don't need protocols and delegates to communicate with other components, but I'll leave it up to you to figure out how to communicate with the controller class using delegation patterns. For reference, you can look at all the code for Policies (`PoliciesCell`, `PoliciesModel` and `PoliciesSectionController`).

So we have a model and a view that exist and we need the model to pass the information to the view. Hmm.... this sounds like a classic MVC architecture 😉.

Head over to the `SectionControllers` directory and create `HelloBoxSectionController.swift`. The class `HelloBoxSectionController` should implement `ListSectionController`. Declare a variable (like `helloBoxModel`) of type HelloBoxModel. Your `init` function here can now take in the model, and assign it to `helloBoxModel`. You also need to implement `sizeForItem`, `cellForItem` and `didUpdate` functions. All of these have standard implementations, and you can refer to most of the other files have examples on how to go about implementing this. The `cellForItem` function will instantiate the cell you created in the previous step, and call the `configure` function. Remember how this function took in a string? Well, now that you have access to `helloBoxModel`, you can get the string you stored as an attribute in the model class and pass it to the configure function! WOOHOO! You've now connected your model and view! 🚀

Now, the last step is to actually tell IGListKit to present the section controller. Head over to `PlacesViewController+Extension.swift` in the `Controllers` directory. Append your model to the array in the `objects` function. This would look something like `objects.append(HelloBoxModel(printString: "Hello World")` Remember that IGListKit will render the components in this order, so add the `append` statement appropriately. Lastly, go to the `listAdapter` function, and add another `if` statement to check if `object` is an instance of the `HelloBoxModel` and render the correct section controller appropriately. Run the app!

**Next steps:**
- look at the `extension`s in this file to see how the delegate pattern is used to interact with different components. 
- look at `PlacesViewController.swift` to see how IGListKit was initialized, and how the view was set up. 
- browse through `API.swift` in the root folder to see how we set up backend connectivity, and then look at `PlacesViewController.swift` to see how these API calls are invoked to fetch or send our data to the backend
- Go the extra mile and be a super-dev! Understand how [our Express-powered backend](https://github.com/cornell-dti/campus-density-backend) and [our GCP-hosted cloud functions](https://github.com/cornell-dti/flux-functions) work. 

## View Controllers
Here is a brief summary of how each view controller works (the first two functions are in `+Extension.swift`):
- `func objects(for listAdapter: ListAdapter) -> [ListDiffable]`
  - Provides the the data models for the list adapter. In Flux, this is the list of sections in each view controller, from top to bottom.
- `func listAdapter(_ listAdapter: ListAdapter, sectionControllerFor object: Any) -> ListSectionController`
  - Turns the objects from the above function into actual section controllers, usually passing the model object.
- `SomeSectionController`
  - Is given a model and gives the view controller `SomeCell` configured with the data in that model.
- `SomeModel`
  - Intended to represent the diffable, immutable data needed for displaying `SomeCell`. Flux generally uses these in a suboptimal way due to how almost all parts of the app are wrapped in section controllers and need models.
- `SomeCell`
  - Cell displaying views to the user. Due to how models work these are refreshed and re-configured whenever something changes. The search bar on the main screen is a notable exception to this.

TL;DR the app is basically a giant collection view