## Overview
The two main view controllers of the app are as follows:
- [`PlacesViewController`](../tree/master/Campus%20Density/Controllers/PlacesViewController.swift) (and [`PlacesViewController+Extension`](../tree/master/Campus%20Density/Controllers/PlacesViewController+Extension.swift))
  - Main page listing all dining locations and quick glance information (density, wait time)
  - Searchable, filterable
  - COVID-era dining policy cell
  - Each location is a tappable card leading to the detail view controller
- [`PlaceDetailViewController`](../tree/master/Campus%20Density/Controllers/PlaceDetailViewController.swift) (and [`PlacesViewController+Extension`](../tree/master/Campus%20Density/Controllers/PlaceDetailViewController+Extension.swift))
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

In addition, there are extensions to several standard classes. For `UIColor` and `UIFont`, these provide constants to standardize styling. However, please be aware that though the names are standardized their application isn't (at the time of writing). Their names can also be misleading as `UIColor.grayishBrown` is #4A4A4A, which is neutral gray, i.e. no brown at all.
