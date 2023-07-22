# Description
Refactor your code so that it adopts the MVVM presentation pattern and a Flow takes care of the List information.

# Requirements
* Change the List used in previous lessons for a Flow of the same.
* Create a ViewModel for the Activity and refactor all the logic from the UI into the viewmodel.
* Refactor the UI so that it uses both the flow and the methods from the viewmodel.

# What to research
* MVVM presentation pattern
* ViewModels and their interaction with Activity
* State Flow

# Tips & Advice
* Have a private mutable flow and then a public, non-mutable flow that is initialized by the mutable flow. The private one will be the writable flow, and the public one will be the read-only flow. Convention has it that the naming is the same, but the private one goes preceded by "_" (i.e. "_listFlow" and "listFlow")
* Keep all logic inside the ViewModel - Activity needs to be just about the UI. 
* Since the Activity has the ViewModel instantiated, it has access to its public methods (the logic mentioned on the item above). That way, you can use viewModel.someMethod as a lambda for the composables.
* Our current List is of type String, so there's no need for a Model class. However, for slightly more complex lists, a Model class would be necessary.