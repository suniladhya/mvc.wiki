It is a Architectural Pattern

Model:
Can contain Data (to be represented to View.)
Can contain Business logic

It can retrieve data from the DB and assign to the Model Object.
eg. Model object will retrieve the Model information from the database, manipulate it and update it data back to the database or use it to render data.

View:
CAN be called GUI.
Contains the front end representation.

Controller:
An Interface between the Model and View.
When a request is received, the MVC Router will execute the respective Action Method of the Controller.
The Action communicates with the Models to retrieve the Data from Model.
(Note: Model is Responsible for Providing Processed Data to Controller)
The Data received from Model is sent to the View Layer.
