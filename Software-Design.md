# Overview
Our project is a webapp, so much of the project does not follow object-oriented software design patterns in handling its requests.

However, each group member had created software design patterns and the group chose to implement some of those patterns into the final project.

## Design Patterns
The following software design patterns were created as part of our software design assignments.
* Mark Slattery: Implemented Chain of Responsibility design pattern for form validation.
* * This was altered slightly to allow validation of each form field, rather than stopping the validation at the first failure, in order to detect all invalid inputs at once for a better user experience
* CJ Fox: Implemented Singleton design pattern for database connection.
* * This design pattern did not get implemented into the final product because Flask framework has built in tools for creating a singleton, so creating a new class for this design pattern would have been redundant.
* Gregory Flores: Implemented builder pattern for the event forms to separate optional inputs for event creation from the required inputs.
* * Not included in the final product.
* Devin Stawicki: Implemented visitor pattern for the bookmarks page to implement different ways of sorting the bookmarks.
* * Not included in final product.
* Racquel Martens: Implemented Composite design pattern for the navigation bar.
* * Not included in final product.
## Design Patterns in the Final Product
* Decorator pattern: Implemented for our map object to implement the appropriate features that are needed for different pages that the map is used.
* Chain of Responsibility: Implemented for form validation.

