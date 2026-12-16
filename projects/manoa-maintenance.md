---
layout: project
type: project
image: img/maintenance.png"
title: Manoa-Maintenance
date: 2026-12-15
published: true
labels:
  - Software Engineering
  - Web Application Development
  - Agile Project Management
summary: "Manoa Maintenance is a web application designed to help University of Hawai'i at Manoa students report and stay informed about nonfunctional campus facilities."
---

## About the Project

[Manoa Maintenance](https://manoa-maintenance.vercel.app) is a web application I developed alongside my ICS 314 teammates [Abigail Butay](https://abbybutay.github.io/), [Justin Camerlingo](https://camerlingo.github.io/), and [Peter Nguyen](https://pkn47.github.io/). The goal of Manoa Maintenance is to provide UH Manoa students a centralized platform to report and locate maintenance issues across campus, such as broken water fountains, vending machines, computers, bathrooms, and sidewalks. 

When a user opens Manoa Maintenance, they are greeted with a landing page. Through the navbar, they can navigate to the submit report page, browse reports page, dashboard page, campus map page, and feedback page. When making a report, users select the location and add a description and image of the broken facility. The report will then be displayed on the browse page for other students to see. Admin accounts can change the status of reports and remove any spam.

We built Manoa Maintenance using Next.js, React, and TypeScript, with PostgreSQL for data storage and Prisma for database management. We also used Leaflet and React Leaflet to implement an interactive campus map, Bootstrap and React Bootstrap to create a consistent user interface including a navbar, and Playwright for automated testing. The live application is deployed on Vercel.

More information on Manoa Maintenance can be found on our project's [home page](https://manoa-maintenance.github.io/).

## My Contributions

As a member of the team, my contributions were:

- Developed the dashboard page, where users can see every report that they submitted as well as their favorited ones.

<div class="text-center p-4">
  <img width="900px" src="../img/finaldashboard_m3.png" class="img-thumbnail" >
</div>

- Developed an interactive campus map that allows users to visualize the locations of reported maintenance issues across campus.

- Implemented additional filtering functionality for the campus map to exclude reports marked as resolved and only show active reports.

<div class="text-center p-4">
  <img width="900px" src="../img/finalmap_m3.png" class="img-thumbnail" >
</div>

- Developed the feedback page, allowing users to provide feedback and suggest improvements to Manoa Maintenance. Users can choose to provide their name and email or remain anonymous, and their responses will be sent to my email inbox for review.

<div class="text-center p-4">
  <img width="900px" src="../img/feedback.png" class="img-thumbnail" >
</div>

- Developed automated end-to-end tests using Playwright to verify the functionality of every page and identify potential issues.

- Maintained the project home page, continuously updating it with new images, descriptions, and milestones as the project progressed.

## My Takeaways

This was my first time developing a functional web application, as well as developing software as part of a team. Although the final project seemed like a daunting task at first, I became more confident as we progressed through each Milestone. 

Concepts I have learned while working on Manoa Maintenance include full-stack development, configuration management, agile project management, coding standards, automated testing, and collaborative software development. Through developing the dashboard, interactive campus map, and feedback page, I gained experience with integrating user interfaces with databases and existing application functionality. I also learned how to use external libraries such as Leaflet to implement interactive features that improve the user-friendliness of the website. 

Working alongside three other teammates taught me the importance of version control and organization. By using GitHub Issues, project boards, and branches, I was able to implemement and test features without interfering with my teammates' work. Additionally, I gained experience with quality assurance using ESLint and Playwright testing. Overall, this project made me appreciate the entire software development process, starting from initial planning, to implementation, and finally deployment. 
 
