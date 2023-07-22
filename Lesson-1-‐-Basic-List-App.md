# Description
Create an app which displays a non-persistent list of sentences.

# Requirements
* Create a new app that uses Compose for its UI
* Allow the user to input new elements to the list
* Display the list, showing changes made by the user in real time

# What to research
* Composable functions
* Columns and Rows
* Text elements
* Buttons
* StateObjects

# Tips & Advice
* Divide the UI into semantic elements (in this case, input element and list element) and create a composable for each. This will give you flexibility to make changes or to reuse the elements.
* In the same spirit, keep the logic outside the composable elements, use lambda parameters. The input composable can be used to add elements to the list here or, for example, to run a search in a different screen.
