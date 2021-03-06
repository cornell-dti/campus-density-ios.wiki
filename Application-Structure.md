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
