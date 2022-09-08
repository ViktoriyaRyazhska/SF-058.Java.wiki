The SportsHub Portal application is a Desktop application build with Spring Boot framework and Angular, following the REST principles. It uses PostgreSQL as database management system, Spring Data and Hibernate. It works in all modern browsers and is suitable as mobile application as well.

SportsHub uses MVC pattern for separation between the software's business logic and display.

  Model: Manages data and business logic
  View: Handles layout and display
  Controller: Routes commands to the model and view parts

### Entities

## Users
* ADMIN
* USER

Users are able to: 
  * register or login 
  * read news related to different kinds of sports
  * subscribe to the sports news of their choice
  * receive the newsletters via email
  * manage the kind of news they want to see (e.g. news related to the specific kind of sports,league or team)
  * manage personal info
  * manage team subscriptions
  * comment on an article

Admins are able to:
  * configure the following parts of the site via the CMS on the website and desktop application:
  - Site footer
  - Site menu (including nested menu dropdowns)
  - Site users
  - Structure of the pages
  - Articles
  - Sports Categories (Leagues)
  - Sports Subcategories
  - Teams
  - Relations between Categories, Subcategories, Teams
  - Site Languages
  - Social Networks support
  - Surveys
  - Banners
  - Advertisements

* add/remove articles and manage them
* create surveys and manage them
* add/remove categories and manage them
* manage comments

## Comments

## Articles

Here is an image of Entities diagram:

![entitiesrelation](https://user-images.githubusercontent.com/62856922/189142844-158cc16e-7219-4f50-9564-6e1a2923008d.jpg)

### Controllers

There are 3 controllers in the project, each responsible for the above-mentioned entities as demonstrated in the image:

![controllers](https://user-images.githubusercontent.com/62856922/189144593-eb4fde2e-0764-4ed8-8f0b-91f94676ea47.png)

### Repositories
The repository is used to hide the details of the data source behind an interface.

![repos](https://user-images.githubusercontent.com/62856922/189145788-d6be2a3f-f7d2-4572-9e0f-659a08b4b9e9.jpg)

### Services
The service layer is used to provide loose coupling and contains the business logic of this app.

![services](https://user-images.githubusercontent.com/62856922/189175634-62ed8c5d-5670-43b3-84e3-8645a96daac2.jpg)













