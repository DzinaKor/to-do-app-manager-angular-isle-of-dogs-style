developed a modular Task Manager app (yeah, one more - sorry) using **Angular 2** (it have entire flour in my heart) to demonstrate frontend architecture and performance optimization skills, implementing route-based **lazy loading** to reduce the initial bundle size.

the app enables users to create and manage tasks, including adding title, description and setting deadlines via a calendar interface.

configured the Angular Router to load feature modules on demand, enabling efficient code splitting and improved code readability. applied a feature-module architecture with clear separation of concerns - core, shared and feature modules - to support maintability.

styled the app with visual inspiration from masterpiece animation "Isle of Dogs" by Wes Anderson - cause, well, even Task Manager app deserves a bit of personality.


tech part: 

## Build
run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

# Routing
this project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.0.0.

## Development server
run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Running unit tests
run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests
run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.
