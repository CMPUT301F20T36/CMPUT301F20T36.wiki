* Product Backlog:


> Good: The updated one is quite nice. One thing that seems to missing on the user story cards is rationale, so the reason why you’d want that feature or it’s utility. Also, in your wiki add something about what your risk and story points mean. So if something has 5 user story points, what does that correspond to in your work flow?

**Descriptions about risk, story point, and priority is denoted in the wifi page. Rationales in each user stories are added. **

**https://github.com/CMPUT301F20T36/CMPUT301F20T36/wiki/Product-Backlog**


* User Interface:

> Excellent: the visualizations are a bit lacking but in terms of outlining each screen and the user story related to it, they cover that sufficiently well. 


* Object-Oriented Analysis: 


> Satisfactory:  They do have some level of separation of concerns, but I feel like their analysis leaves a lot lacking. For instance they have no classes corresponding to the user interface elements. There probably should be classes like login, main screen, edit widget, etc. etc. in the diagrams. There also seems to be misuse of general nomenclature for UML class diagrams. For instance none of the associations (lines between classes) are numbered so it isn’t clear how many instances of each class are associated with each other. 


> Some of the class names are also a bit confusing and sound like they should be functions. For example see the Requesting, accepting and borrowing classes which as currently structured could probably have some sort of super class as they’re currently written since they seem to all depend on the ScanISBN and having some map of User access. For these “actions” I think there should maybe something more like “transaction handler class” which then has a function of handling borrowing, accepting, or scanning ISBN. Then you have an ISBN class which has the logic for the ISBN stuff. This is just a thought, and as you start programming I think it’ll be clearer how you should design your application. 

**The UML class diagram is updated. The new UML diagram includes the activities, interfaces/API and modified the models. Relationship between the entities are designed more clearly. Notes are added for unclear interfaces and activities. **

**Requesting, accepting and borrowing classes are shown as activities in the updated UML diagram. **


**https://github.com/CMPUT301F20T36/CMPUT301F20T36/wiki/UML-Diagram#part-3**
