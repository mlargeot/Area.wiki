# Comparative study

## Backend

Our backend team is made up of Morgan Largeot, Maxence Largeot and Alexis Boil. we have tested a lot of backend frameworks here we weigh the pros and cons.

| Feature      | NestJS                                    | ExpressJS            | Fastify    | FastAPI                                         |
|--------------|-------------------------------------------|----------------------|------------|-------------------------------------------------|
| Language     | Javascript                                | Javascript           | Javascript | Python                                          |
| Architecture | Modular, scalable                         | Flexible, minimalist |            | Starlette-based, high-performance               |
| Features     | Dependency injection, modules, decorators | Middleware, routing  |            | Dependency injection, automatic data validation |
| Community    | Growing, active                           | Mature, large        |            | Growing rapidly                                 |

### Final Choice:

We chose **NestJS** because we wanted to leverage TypeScript's type system to reduce errors and improve code maintainability. Its modular structure aligns well with our vision of creating a scalable and well-organized backend. NestJS is more adapted for big architecture like this project, also we dont want to use python. All those framework offer all package we need.

## Database



## Frontend

| Feature         | React Native     | React            | Tamagui        | Flutter               |
|-----------------|------------------|------------------|----------------|-----------------------|
| Devices         | Mobile and web   | Web              | Mobile and web | Mobile                |
| Performance     | ok               | ok               | Excellent      | Excellent             |
| Customization   | High             | High             | High           | High (w. theming)     |
| Core Technology | JS               | JS               | Dart           | React-based framework |
| Community       | Large and mature | Large and mature | Growing        | Growing very fast     |

### Final Choice - Why tamagui

Our main desire was to have a single code base for web and mobile. We could have simply done react native - web, but when a solution such as tamagui which is made to create a web and mobile application in one, which is optimized and offers a wide range of UI components. This choice seems to us to be the right one.

***
