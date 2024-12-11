<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

## Summary
- [Introduction](#introduction)
- [Why Choose React Native with Tamagui?](#why-choose-react-native-with-tamagui)
- [Project Architecture Documentation](#project-architecture-documentation)
- [How to Add New Features](#how-to-add-new-features)


# **Introduction**
AREA (Automate, React, Execute, Adapt) is a cross-platform application built with React Native and the Tamagui framework, designed to seamlessly connect various services and automate tasks based on user-defined triggers and actions. Inspired by "If This Then That" (IFTTT), AREA empowers users to create custom workflows that integrate their favorite services, enhancing productivity and convenience.

By leveraging React Native for its cross-platform capabilities and Tamagui for its optimized design system, AREA delivers a smooth and responsive experience on both mobile and web. The application’s modern architecture ensures scalability, while the use of Tamagui enables consistent styling and fast performance, making AREA a cutting-edge solution for automation enthusiasts.

# **Why Choose React Native with Tamagui?**

React Native, paired with Tamagui, offers a powerful solution for building performant, cross-platform applications with a unified codebase. This combination allows developers to create seamless mobile (iOS & Android) and web experiences, leveraging optimized styling, a consistent design system, and the flexibility of React’s ecosystem. Tamagui enhances React Native by addressing style performance and simplifying responsive design, making it the perfect choice for modern frontend development.

# **Project Architecture Documentation**

This document outlines the structure of the project and provides instructions for adding new pages, components, and functionality. The project is built using React Native with Tamagui, adhering to a modular and scalable architecture.

**Project Structure Overview**

- ```app/```
   - Contains the main application routes and layout files.
   - Subfolders like ```auth``` and ```protected``` organize pages with specific purposes.
   - ```_layout.tsx```: Defines the shared layout for the app.
   - ```index.tsx```: Represents the entry point or home page.
- ```assets/```
   - Stores static assets such as images, fonts, and other media files.
- ```components/```
   - Contains reusable UI components to maintain consistency across the app.
- ```hooks/```
   - Houses custom React hooks to encapsulate and reuse logic.
- ```context/```
   - Includes context providers for managing global state or application-wide configurations.
- ```routes/```
   -May include route-specific logic or configurations for navigation.

# **How to Add New Features**

1. **Adding New Pages**
   - Create a new folder inside the ```app/``` directory for the page.
   - Add an ```index.tsx``` file to define the page logic and UI.
   - Optionally, include a ```_layout.tsx``` file to customize the layout for this page or group of pages.
   - Update navigation routes if required, ensuring the page is linked correctly.
   - Example:
```
app/
  - newPage/
      - index.tsx
      - _layout.tsx
```

2. **Adding Reusable Components**
   - Create a new file or folder inside the ```components/``` directory.
   - Keep the component reusable and styled using Tamagui.
   - Ensure the component is well-documented and follows the existing styling conventions.
   - Import and use the component where necessary in your pages or other components.
   - Example:
```
components/
  - Button.tsx
  - Card/
      - index.tsx
      - Card.styles.ts
```

3. **Creating Custom Hooks**
   - Create a new file inside the ```hooks/``` directory.
   - Use the ```use``` prefix for naming the hook (e.g., ```useAuth.ts```).
   - Encapsulate reusable logic and keep it modular.
   - Example:
```
components/
  hooks/
  - useAuth.ts
```

4. Adding Global State with Context
   - Create a new context provider in the ```context/``` directory.
   - Define the context, its provider, and any associated hooks.
   - Wrap the provider in ```_layout.tsx``` or ```index.tsx``` to make it available across the app.
   - Example:
```
context/
  - appletContext.tsx
  - navigationContext.tsx
```

5. Managing Static Assets
   - Add images, fonts, or other media files to the ```assets/``` directory.
   - Use appropriate folder naming for organization (e.g., ```assets/images```, ```assets/fonts```).
   - Reference these assets in your components or pages using relative paths.

# **Best Practices**

1. Keep Components Reusable: Design components to be flexible and reusable across multiple pages.

2. Use Context for Global State: For shared data like authentication, theme, or user settings, prefer context over props drilling.

3. Encapsulate Logic in Hooks: When logic is shared between components, abstract it into custom hooks.

4. Organize Pages by Functionality: Group related pages and components to maintain a clean and scalable structure.

5. Follow Tamagui Styling: Leverage Tamagui's theming and performance optimizations for consistent design.

---
Previous page: [Backend](https://github.com/mlargeot/Area/wiki)<br>
Next page: [Home](https://github.com/mlargeot/Area/wiki)<br>