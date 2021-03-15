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