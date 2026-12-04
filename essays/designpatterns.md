---
layout: essay
type: essay
title: "Pattern Behind the Pixels"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Design Patterns
  - Next.js
  - Prisma
  - React
---

An important aspect of building a successful web application is not just writing code but figuring out how to organize it so everything works together. This became clearer as I began working on the final project of ICS 314, where my teammates and I are working on a web application named Manoa Maintenance. Our application was made with students in mind, aiming to help spread awareness of maintenance problems around the UH Manoa campus. Students can make their own reports and browse what other students have already reported. I mostly worked on implementing the User Dashboard page, which helped me understand how design patterns are used in real applications.

## Blueprint Behind the Dashboard

Design patterns are reusable approaches to issues in software development. So instead of creating a new solution each time an issue pops up, software developers can follow approaches that have already been used by others. A design pattern that relates to our project is Model-View-Controller (MVC), which separates an application into three main responsibilities: managing data (Model), displaying information (View), and connecting the two together (Controller). 

<img src="../img/dash.png" class="img-fluid rounded w-100">

While implementing the dashboard for Manoa Maintenance, I worked with a structure that follows the MVC principles. The model is represented by the PostgreSQL database and Prisma models, where our information about maintenance reports are stored. The view is the dashboard interface built with Next.js and React, displaying information through summary cards and tables. The controller-like logic is handled by Next.js server-side code, which checks the logged-in user's session and utilizes Prisma to retrieve the correct information from the database.

For example, when a user opens the dashboard, the application identifies them through Auth.js, then retrieves the maintenance reports associated with that user's email. The dashboard then displays the results in organized tables for the user to see. Instead of manually entering report information into the page, the application retrieves it from the database. 

## Putting the Pieces Together

A benefit of this approach is that it made working with a team easier. Since our project has multiple people working on different features, separating database operations from the interface allows us to work on different parts of the application. For example, one person can implement the Submit Report page while the dashboard continues to retrieve information from the database. They can work together as long as both features use the same database structure correctly.

However, design patterns are not always perfect solutions, as separating an application into different responsibilities can introduce more complexity. While working on the dashboard, I had to understand how authentication, Prisma queries, and React components connected. Although there was a learning curve, it made the purpose of each part of the application easier to understand. Developing the dashboard helped me realize how the code is organized is equally as important as what the code actually does. By using MVC principles in Manoa Maintenance, I gained a better understanding of how a database, application logic, and user interface can work together to make a functional web application. 



#### Use of AI
I used ChatGPT for essay organization as well as checking for spelling and grammar errors.
