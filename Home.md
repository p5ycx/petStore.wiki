Welcome to the petStore wiki!


Approach taken to develop the project : -


Used SpringBoot framework for quick development of the services.

Usage of H2 in mem database in order to simply the live data processing.

Used concepts provided by JPA and Hibernate in order to map the database objects to JAVA objects and easy access and retrieval to them.

Used the MapStruct mapping library in order to manage mapping between dto and entity.

Developed a pet Model with the provided fields and create a data transfer object inorder to do the processing on it. As it is not a good practice to do the data processing directly on any schema objects.

Created the RestEndpoints with a service layer to handle the processing of the data sent as a response.

Written Test cases as the service layer needs to tested thoroughly .

Added OpenAPI - UI dependency  In order to allow easy access to endpoints.




----------------------------------------------------------------------------

Future enhancements ---


Logic for serializing the objects can be added in order to persist the information of pets.

Can be enhanced with a Relational Database in order to have the pet stored in memory.

Can be enhanced more with more endpoints where we can create different groups of pets and allow a retrieval of the pets.


More tests could be added further for more robust development
------------------------------------------------------------------------------


Please Read Readme.md for execution steps.

