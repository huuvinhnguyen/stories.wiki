# Architecture patterns
## MVC 
* Model: The Model is where your data resides. Things like persistence, model objects, parsers, managers, and networking code live there.
The View informs the Controller when a user interaction takes place

The Controller updates the View when the data changes

The Controller updates the Model when the data changes

The Model notifies the Controller when data changes

* View: layer is the face of your app.
* Controller: 

## Viper
* View: Display what it is told by the Presenter and relays what user input back to the Presenter
* Interactor: contains the business logic as specified by a use case
* Presenter: contains the view logic for preparing to display
* Entity: contains basic model objects used by interactor   
* Router: contains navigation logic for describing which screens to go in which order
https://www.youtube.com/watch?v=CkylrfKvf1A
## MVVM
* Model
* View
* Viewmodel
https://www.raywenderlich.com/6733535-ios-mvvm-tutorial-refactoring-from-mvc
*OOP

# ARC
# Autolayout
# SwiftUI
## compare swiftUI & UIKit
# IOS life cycle
# Unit test
# Review code
# Clean code principles SOLID
# Functional programming
# Observer pattern