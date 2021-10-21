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

# Autolayout
kw: constrains, multiple views,
https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/index.html
# SwiftUI
## compare swiftUI & UIKit
# IOS life cycle
https://developer.apple.com/documentation/uikit/app_and_environment/managing_your_app_s_life_cycle
# Unit test
# Review code
# Clean code principles SOLID
# Functional programming
* First-Class and Higher-Order Functions
* In FP languages, functions are first-class citizens. You treat functions like other objects that you can assign to variables.

* Because of this, functions can also accept other functions as parameters or return other functions. Functions that accept or return other functions are called higher-order functions.

* In this section, you’ll work with three of the most common higher-order functions in FP languages: filter, map and reduce.
# Observer pattern
https://www.raywenderlich.com/books/design-patterns-by-tutorials/v3.0/chapters/8-observer-pattern
* The subscriber is the “observer” object and receives updates.
* The publisher is the “observable” object and sends updates.
* The value is the underlying object that’s changed.
## KVO (key-value observing)
https://developer.apple.com/documentation/swift/cocoa_design_patterns/using_key-value_observing_in_swift
## RxSwift
Reactive programming in Swift is expressed through Observable<Element> interface
ReactiveX An API for asynchronous programming with observable streams -> reactiveX.io
# Atomic & Nonatomic
## Atomic
`atomic means only one thread access the variable (static type).`
`atomic is thread safe.`
`But it is slow in performance`
`atomic is the default behavior`
`Atomic accessors in a non garbage collected environment (i.e. when using retain/release/autorelease) will use a lock to ensure that another thread doesn't interfere with the correct setting/getting of the value.`
`It is not actually a keyword.`
## Nonatomic
`nonatomic means multiple thread access the variable (dynamic type).`
`nonatomic is thread-unsafe.`
`But it is fast in performance`
`nonatomic is NOT default behavior. We need to add the nonatomic keyword in the property attribute.`
`It may result in unexpected behavior, when two different process (threads) access the same variable at the same time.`
# ARC (Automatic Reference Counting)
## I. What are retain cycles and memory leaks?
`A memory leak in iOS is when an amount of allocated space in memory cannot be deallocated due to retain cycles. Since Swift uses Automatic Reference Counting (ARC), a retain cycle occurs when two or more objects hold strong references to each other. As a result these objects retain each other in memory because their retain count would never decrement to 0, which would prevent deinit from ever being called and memory from being freed.`
## Strong, weak, unowned
* Strong: increase the counting number
* Weak: not increase the counting number
* Unowned: not increase the counting number but make sure not nil
