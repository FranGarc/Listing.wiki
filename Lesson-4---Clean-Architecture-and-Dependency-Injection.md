# Description
Refactor the code to approach Clean Architecture and implement dependency injection via Dagger Hilt.

# Requirements
* Simulate Clean Architecture structure by creating domain and data packages at the same level than ui package. Create also the approppriate subpackage structure.
* Create a Database interface with a dummy method and a class that implements it. 
* Create a LocalRepository interface with a method. Create also a class that implements said interface by callinbg the database dummy method.  
* You'll need to Provide the dependencies (Database, ViewModel, etc)

# What to research
* Clean Architecture
* S.O.L.I.D. principles
* 3 Layers Architecture
* Dependency Injection
* Dagger Hilt:
  * Modules
  * Provides 
  * Injects
  * HiltViewModel
  * HiltAndroidApp
* Suspension functions & Coroutines

# Tips & Advice
* Three-Layer Architecture:
  * 3LA is one of the common implementations of Clean Architecture. It separates the code into the layers View (UI), Domain (Business Logic), and Data (origin of data, either local or remote).
  * 3LA states that the View layer only "knows" (depends on code from) the Domain layer; and that the Data layer only "knows" the Domain layer, but neither of those two "knows" each other, nor does Domain "knows" View nor Data. That's what Dependency Injection is for.
* UI (Activity or Fragment) will call upon ViewModel methods. The ViewModel will call upon Domain methods. The Domain classes will call upon Data methods.
* Dependency Injection:
  * At its core, it's just providing class A (client) with instanciated class B (service) so that the client can call upon the service's methods. It's usually done via constructor.
  * It works by following the Dependency Inversion principle. And, in our case, the Dagger Hilt framework. This is why we create Interfaces that are only implemented once in the app. It makes easier to change the implementation of said Interface (i.e. say we change the Data Source from local database to remote API).