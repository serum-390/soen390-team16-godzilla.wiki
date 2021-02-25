# SOEN-390 Sprint 2 Demo

## Changelog summary

- Database connectivity
- Authentication: basic implementation for now, expandable in future release
- Added REST APIs, including: sales, inventory, bill of materials
- Unit testing for most of the REST APIs: more to come as the team learns Spring
  WebFlux testing and React testing
- Many frontend changes: inventory, sales, customer management, custom logo
  made
- New docs delivered: defects tracking report, Sprint 3 release plan, ui
  modeling (mockups), user story backlog for sprint 3
- Fix the issues from the Sprint 1 product owner feedback

## Difficulties

Discussion of the difficulties encountered during this Sprint

### *Learning the tech stack - Spring WebFlux and React.js*

- The stack used for the app is completely new for all team members
- Spring is an industrial-strength product, with a steep learning curve for
  beginners
- Spring WebFlux is a new stack offered by Spring; less documentation, fewer
  tutorials
- The non-blocking, reactive programming model offered by Project Reactor, used
  in WebFlux, is more difficult to reason about, but offers many performance
  benefits
- All code in the backend must be asynchronous: async REST APIs, async database
  drivers, etc.
- Even unit testing uses non-blocking APIs
- Frontend JavaScript code also makes extensive use of asynchronous APIs
- On top of learning the fundamentals of Spring framework: Inversion of Control
  and Dependency Injection
- Overall, Spring IoC/DI + non-blocking + functional-style programming => many
  new things to learn for beginners on this stack

### *Cloud and local development differences*

- A big priority to continue maintaining the cloud environment
- App needs to be configurable, aware of whether it is in production or dev
  environment
- Database connection needs to be configurable - app can be told to connect to
  any Postgres DB
- ECS cluster runs multiple containers - sharing AWS RDS database
