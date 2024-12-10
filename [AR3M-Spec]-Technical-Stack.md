<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# Comparative study

## Table of Contents

- [Backend](#backend)
    - [Framework Comparison](#framework-comparison)
    - [Final Choice](#final-choice)
- [Database](#database)
    - [Database Comparison](#database-comparison)
    - [Final Choice](#final-choice---why-mongodb)
- [Frontend](#frontend)
    - [Framework Comparison](#framework-comparison-1)
    - [Final Choice](#final-choice---why-tamagui)
- [Technology Justification for the Project](#technology-justification-for-the-project)
    - [Selected Technologies](#1-mongodb-nosql-database)
    - [Targeted Services](#targeted-services)
    - [Login Services](#login-services)
    - [Conclusion](#conclusion)

## Backend

Our backend team is made up of Morgan Largeot, Maxence Largeot, and Alexis Boil. We have tested many backend frameworks, and here we weigh the pros and cons.

### Framework Comparison

| Feature      | NestJS                                    | ExpressJS            | Fastify    | FastAPI                                         |
|--------------|-------------------------------------------|----------------------|------------|-------------------------------------------------|
| Language     | Javascript                                | Javascript           | Javascript | Python                                          |
| Architecture | Modular, scalable                         | Flexible, minimalist |            | Starlette-based, high-performance               |
| Features     | Dependency injection, modules, decorators | Middleware, routing  |            | Dependency injection, automatic data validation |
| Community    | Growing, active                           | Mature, large        |            | Growing rapidly                                 |

### Final Choice

We chose **NestJS** because we wanted to leverage TypeScript's type system to reduce errors and improve code maintainability. Its modular structure aligns well with our vision of creating a scalable and well-organized backend. NestJS is better suited for a large architecture like this project, and we also prefer not to use Python. All these frameworks offer the packages we need.

## Database

### Database Comparison

| Criteria          | MongoDB                     | PostgreSQL                | Redis                             |
|--------------------|-----------------------------|---------------------------|------------------------------------|
| Type              | NoSQL (document-oriented)  | SQL (relational)          | NoSQL (key-value)                |
| Data Structure    | JSON/BSON (dynamic)        | Relational tables         | Key-value and simple structures  |
| Flexibility       | Very high                  | Low (rigid schema)        | Moderate                         |
| Performance       | Good for non-relational    | Optimized for relations   | Ultra-fast for read/write        |
| Scalability       | Horizontal (sharding)      | Vertical or limited       | Horizontal                       |
| Use Cases         | Semi-structured data       | Complex transactions      | Cache, sessions, real-time apps  |
| ACID Compliance   | Partial                    | Complete                  | No (except Redis Cluster)        |
| Community         | Large and active           | Very large and mature     | Large and specialized            |
| Learning Curve    | Easy                       | Medium to hard            | Easy                             |
| Advantages        | Flexible, scalable         | Robust, reliable          | Extremely fast                   |
| Limitations       | Less performant for joins  | Unsuitable for dynamic    | Not for long-term storage        |

### Final Choice - Why MongoDB

Our primary motivation was to align the database choice with the existing skills within the team while meeting the technical requirements of the project. MongoDB stands out as a logical decision due to its adaptability and simplicity, making it a powerful tool to fulfill the project’s needs. By leveraging MongoDB, we minimize the risks associated with a steep learning curve or unnecessary complexity, ensuring efficiency and scalability for the project.

## Frontend

### Framework Comparison

| Feature         | React Native     | React            | Flutter        | Tamagui                |
|-----------------|------------------|------------------|----------------|-----------------------|
| Devices         | Mobile and web   | Web              | Mobile and web | Mobile                |
| Performance     | OK               | OK               | Excellent      | Excellent             |
| Customization   | High             | High             | High           | High (w. theming)     |
| Core Technology | JS               | JS               | Dart           | React-based framework |
| Community       | Large and mature | Large and mature | Growing        | Growing very fast     |

### Final Choice - Why Tamagui

Our main desire was to have a single code base for web and mobile. We could have simply done React Native - Web, but when a solution like Tamagui exists, which is optimized and provides a wide range of UI components, it becomes the ideal choice for creating a unified web and mobile application.

## Technology Justification for the Project

For our project, which aims to replicate the functionalities of **IFTTT** with a web and mobile application, we have selected the following technologies:  

### 1. MongoDB (NoSQL Database)  

MongoDB is ideal for storing unstructured data, such as triggers and actions in IFTTT-like workflows.  
- **Scalability**: Efficient handling of large datasets, critical for integrating multiple services.  
- **Available Packages**: Libraries like **Mongoose** simplify integration with NestJS, offering flexible data manipulation.  

### 2. NestJS (Backend Framework)  

NestJS is a modern, extensible framework perfect for building robust APIs for complex applications.  
- **Built-in Support for REST and GraphQL APIs**: Essential for interacting with third-party services.  
- **Available Packages**: Modules like **@nestjs/axios** (for HTTP calls) and **Passport** (for OAuth2 authentication).  
- **Enhanced Productivity**: Modular structure simplifies handling webhooks and automation workflows.  

### 3. Tamagui (UI for Web and Mobile Apps)  

Tamagui enables the creation of high-performance, shared interfaces between web and mobile platforms.  
- **Advantages**: Rapid development of modern, unified interfaces with a single codebase.  
- **Available Packages**: Seamless integration with React Native for Android and React for the web.  
- **Ease of Design**: It's easy to make clean and visually appealing interfaces.

## Targeted Services  

We plan to integrate with the following services to enable automations:  
- **Discord**: Sending messages and notifications via webhooks.  
- **GitHub**: Managing issues, pull requests, and synchronizing workflows.  
- **Google**: Integration with Sheets, Calendar, and Gmail.  
- **Facebook**: Automations for pages and posts.  
- **Android (mobile app only)**: Native notifications and system-specific actions.

## Login Services  

We plan to support authentication via:  
- **Discord**  
- **Google**

### Conclusion  

These technologies provide a solid foundation for developing an IFTTT-like platform, thanks to their flexibility, active communities, and extensive libraries that simplify integration with third-party services.

--- 

Previous page: [Get started]()<br>
Next page: [Accessibility](https://github.com/mlargeot/Area/wiki/%5BAR3M-Spec%5D-Accessibility)<br>
