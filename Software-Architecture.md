![alt text](https://github.com/tido4410/moviedatabaseapi/blob/master/img/architecture.png)

### API
-  Do requests to some service;

### Network Monitor 
- Provides a feedback to the activity about the connection status (wi-fi or 3G).

### DAO (Data Access Object) 
- Provides the access to the database

### Models 
- This module provides the data classes used to group the info according to the business rules,

### User Interface
- I used the MVP pattern to practice. In this pattern to each screen is necessary to create a Presenter and a View interfaces. The Presenter will be used to control the events and object manipulation (models). The view has the widgets used in the screen.