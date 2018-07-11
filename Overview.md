The application is implemented using windows form with code re-usability and maintainability in mind. Therefore, following decisions are made when designing the application:

* The application follows **MVC** architecture to separate business logic processing and output rendering, so that: 
  * the implementation is largely simplified as each component has less concerns and better defined responsibilities;
  * this leads to better maintainability overall.

* The application utilizes factory method pattern for easy object creation and strategy pattern due to the preference of composition over inheritance, re-usability and test-ability:
  * at first glance, use of inheritance is more intuitive since it allows each component to share the same set of base behaviors while still having their unique property/behavior;
  * a closer review on the component relationships concludes that relying on inheritance heavily will create a deep level of class hierarchy that will become hard to manage and maintain;  
  * for instance, all converters do the same thing: converting from one particular unit to another unit and providing a number pad for users to input values, the only difference is the conversion rule used by each converter (e.g. Angle Converter Vs. Length Converter); in addition to that, all calculators need to handle arithmetic operations but not necessarily in the same way, or partially the same (consider standard vs scientific calculator); and they may or may not display output in the same way. As more types of calculators/converters being supported, the class hierarchy will be unnecessarily complex and hard to manage.
  * strategy pattern allows easy injections to composite different objects as needed using a minimal set of services. This leads to less code duplication and enhances code re-usability;
  * it also results in a system with low coupling, which allows easier refactor/re-implementation of a particular [module/service][modules].
  * the low coupling also allows easier unit-testing and providing mock/fake objects for testing.

[modules]: Modules