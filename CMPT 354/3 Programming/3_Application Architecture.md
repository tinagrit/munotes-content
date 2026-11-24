Lecture 10

## Application architecture

### Presentation layer
In a static website, when the client accesses a URL, the request is sent to the server **through HTTP**. The server then replies with the webpage in **.html**. 

The **.html** may be accompanied by a *stylesheet* **.css** and a user side *script* **.js**. This handles all user interactions with the webpage.

![[chart24.png|450]]

### Business logic layer
By making the website **dynamic** (use some [[1_SQL through API#Python SQLAlchemy|database connection]]), we could make the presentation layer directly handle the logic and data, but it will result in tedious and unscalable code.

We always want to **separate data from presentation**.

![[chart25.png|700]]

The URL that the user calls can *invoke* the presentation layer to call a function that requests access to data from the logic layer. The logic layer then makes the SQL query, processes the data, then returns with the processed data.

The presentation layer then uses this data to turn it to properly formatted HTML.

This is called a **two-tier architecture** system.

### Data management layer
We can extend this further, and isolate the data management to one layer. 

The data needs to be exchanged between the now-middle tier (business logic) and the database servers.

![[chart26.png|700]]

This is called a **three-tier architecture** system.

For example, in a course enrolment platform:
- **Data management**: student information, course information, availability
- **Business logic**: logic to add a course, drop a course, create a course
- **Presentation**: log in, display human-readable forms

