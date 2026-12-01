# War-Games-League

The Multi-Game Wargaming League is a cross-game competition designed to encourage participation in a variety of tabletop wargames, bring players of different experience levels together and reward both competitive results and willingness to take on challenges.

Although the outcome is to provide a set of rules for managing a Gaming League the *purpose* of this repository is really to test an approach for creating an application using AI Prompts to generate all the intermediate artefacts normally found in an end-to-end enterprise application.
I wanted to see how much could be done using the licence-free version of CoPilot and a hands-off development process.

Hence the repository is split into the following folders.

-    [Docs](docs) contains the human-focussed instructions for how to organize, manage and participate in the Gaming League. This is the equivalent of a User Guide or Business Requirements Documents that describes what an application needs to do.
-    [Generation](generation) defines the development process and the prompts used to generate each of the design artefacts and, subsequently, the source code that implements those designs. 
-    [Design](design) contains specifications for various aspects of the application e.g. the Domain Model, Interfaces and Processes that then needs to be implemented.  
-    [Source](src)

The main reason for wanting  to generate formal specifications (instead of going straight from business requirements to source code) is that AI can then be used to test the specifications before any application software is created.

This "testability" aspect of a formal specification is a key requirement in large scale distributed applications (which most Enterprise Applications are nowadays) because...
1. geographically distributed development teams are likely to implement different functional components without daily engagement with each other 
2. ...and implement at different times according to the component development teams local priorities
3. ... and it's more costly to discover issues with either requirements or design specifications as part of the final application acceptance testing

In a well-defined development process because the design specifications should be defined in some platform independent language (the "What Noty How" principle) then the AI Generation scripts used to generate them should also be platform independent.
That means, in theory, that they could be applied to some other subject area without any modification.

The documentation is published to GitHub pages at https://AdrianMiley.github.io/War-Games-League/
