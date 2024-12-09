<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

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

Criteria | MongoDB | PostgreSQL | Redis
-- | -- | -- | --
Type | NoSQL (document-oriented) | SQL (relational) | NoSQL (key-value)
Data Structure | JSON/BSON (dynamic, flexible) | Relational tables | Key-value and simple structures
Flexibility | Very high | Low (rigid schema) | Moderate (simplified design)
Performance | Good for non-relational data | Optimized for complex relations | Ultra-fast for read/write
Scalability | Horizontal (native sharding) | Vertical or limited extensions | Horizontal (natural)
Use Cases | Semi-structured data, modern apps | Complex transactions, strong relations | Cache, sessions, real-time processing
Query Complexity | Moderate (powerful aggregations) | Very high (advanced SQL, joins) | Low (simple queries)
ACID Compliance | Partial (supports transactions) | Complete | No (except with Redis Cluster)
Community & Support | Large and active | Very large and mature | Large and specialized
Ease of Learning | Medium to easy | Medium to hard | Easy
Key Advantages | Flexible, modular, scalable | Very robust, reliable | Extremely fast
Limitations | Less performant for complex relations | Not suitable for dynamic schemas | Not designed for long-term storage

### Final Choice - Why MongoDB

Our primary motivation was to align the database choice with the existing skills within the team while meeting the technical requirements of the project. MongoDB stands out as a logical decision due to its adaptability and simplicity, making it a powerful tool to fulfill the project’s needs. By leveraging MongoDB, we minimize the risks associated with a steep learning curve or unnecessary complexity, ensuring efficiency and scalability for the project.


## Frontend

| Feature         | React Native     | React            | Flutter        | Tamagui                |
|-----------------|------------------|------------------|----------------|-----------------------|
| Devices         | Mobile and web   | Web              | Mobile and web | Mobile                |
| Performance     | ok               | ok               | Excellent      | Excellent             |
| Customization   | High             | High             | High           | High (w. theming)     |
| Core Technology | JS               | JS               | Dart           | React-based framework |
| Community       | Large and mature | Large and mature | Growing        | Growing very fast     |

### Final Choice - Why tamagui

Our main desire was to have a single code base for web and mobile. We could have simply done react native - web, but when a solution such as tamagui which is made to create a web and mobile application in one, which is optimized and offers a wide range of UI components. This choice seems to us to be the right one.

***

# Technology Justification for the Project

For our project, which aims to replicate the functionalities of **IFTTT** with a web and mobile application, we have selected the following technologies:  

## 1. **MongoDB** (NoSQL Database)  
MongoDB is ideal for storing unstructured data, such as those between triggers and actions in IFTTT-like workflows.  
- **Scalability**: Efficient handling of large datasets, critical for integrating multiple services.  
- **Available Packages**: Libraries like **Mongoose** simplify integration with NestJS, offering flexible data manipulation.  

## 2. **NestJS** (Backend Framework)  
NestJS is a modern, extensible framework perfect for building robust APIs for complex applications.  
- **Built-in Support for REST and GraphQL APIs**: Essential for interacting with third-party services.  
- **Available Packages**: Modules like **@nestjs/axios** (for HTTP calls) and **Passport** (for OAuth2 authentication).  
- **Enhanced Productivity**: Modular structure simplifies handling webhooks and automation workflows.  

## 3. **Tamagui** (UI for Web and Mobile Apps)  
Tamagui enables the creation of high-performance, shared interfaces between web and mobile platforms.  
- **Advantages**: Rapid development of modern, unified interfaces with a single codebase.  
- **Available Packages**: Seamless integration with React Native for Android and React for the web.  
- **Easy graphics**: Its easy to make things good and clean.

## Targeted Services  
We plan to integrate with the following services to enable automations:  
- **Discord**: Sending messages and notifications via webhooks.  
- **GitHub**: Managing issues, pull requests, and synchronizing with workflows.  
- **Google**: Integration with Google Sheets, Calendar, and Gmail.  
- **Facebook**: Automations for pages and posts.  
- X**Android (mobile app only)**: Native notifications and integration with system-specific actions.

## Login Services
We planned to handle connection with:
- Discord
- Google

### Conclusion  
These technologies provide a solid foundation for developing an IFTTT-like platform, thanks to their flexibility, active communities, and extensive libraries that simplify integration with third-party services.  
