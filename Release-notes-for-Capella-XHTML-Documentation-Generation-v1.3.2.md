# Compatibility

This release is compatible with Capella 1.3.0 and Capella 1.3.1

# Modifications

## User eXperience improvement

* Performance improvement
* Progress bar feedback improvement
* Details the progress of the different generation phases

## New contents / content improvements

* Navigable tree of diagrams in architecture level page
* Navigable tree of applied (legacy) requirements on model elements pages
* Status and review information displayed on each page
* Progress overview table displayed in root model page
* ComponentExchanges and PhysicalLinks dedicated pages
* New sections in the Function and Component Port pages
* Diagrams navigation: resolving issues of overlapping elements
* Various fixes: ExchangeItems, StateMachine, Component, Function, Exchanges pages

## Extensions

* Support the contribution with new HTML page and content generation

## New features

* Enable/disable generation of the new pages: FunctionalExchange, ComponentExchange and PhysicalLink
* Enable/disable generation of the Progress Overview and the status

# List of fixes

Former Polarsys bugzilla bugs not accessible anymore:
* [2536] OperationActivity page has no link to OperationalInteractions
* [2539] Contributing with new HTML pages for model elements
* [2547] Tree view of diagrams in architecture levels
* [2648] Display distinction between FunctionalChains/OperationalProcesses, Activity/Function, Interaction/FunctionExchange
* [2649] Pseudo-state elements pages are not generated
* [2654] NPE when no status in project
* [2656] Elements navigation action area overlapping
* [2658] Communication means navigation links does not exists
* [2659] Source and target sections shall not exist for Interactions and Operational Communication means
* [2666] Improve generation performances
* [2672] Improve generation performances for diagrams generation
* [2673] Index not displaying when newline in element name
* [2675] Preferences initialization