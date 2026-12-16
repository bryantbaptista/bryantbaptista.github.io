---
layout: essay
type: essay
title: "Software Engineering, Useful or Not?"
# All dates must be YYYY-MM-DD format!
date: 2026-12-15
published: true
labels:
  - Software Engineering
  - Coding Standards
  - Configuration Management
  - Agile Project Management
---

During ICS 314, I learned that software engineering goes beyond the simple idea of creating a website. It also involves managing changes, organizing projects, collaborating with others, and maintaining quality. Although the course focused on web application development, many of the concepts that I learned can be applied to other areas of engineering. Some of these concepts that I found valuable were configuration management, project management, and coding standards.

## Configuration Management

Configuration management is the process of tracking, organizing, and controlling changes to software during its development. Its purpose is to ensure consistency and prevent conflicts, allowing developers to go back to previous versions if needed.

Throughout ICS 314, I gained experience with configuration management by using Git and GitHub. While I have used GitHub in the past, I did not use it to the same scale as I did for ICS 314. During this class, I became more familiar with creating repositories and branches, committing changes, and merging branches. In the beginning, I viewed these procedures as additional steps to submit assignments. However, I eventually realized how important it was while working on our the final project, Manoa Maintenance. Since there were multiple people modifying the same application, creating separate branches allowed us to develop and test features independently and fix any issues before integrating them into the main branch.

Configuration management can also be applied to projects not involving web applications. One instance I can think of is a robotics class where students work as a team. Each student may be responsible for developing different parts of a robot's software. Version control allows them to modify and test their respective components while keeping a stable version of the overall system untouched. 

## Agile Project Management

Agile project management is an approach to managing projects that focuses on collaboration, adaptability, and incremental development. Instead of developing an entire project at once, teams split projects into smaller tasks and adjust workflow based on progress and feedback.

In the final project, we used Issue Driven Project Management which involved creating individual issues to represent tasks that needed to be addressed. During the development of Manoa Maintenance, our team used GitHub issues and project boards containing Todo, In Progress, and Done columns. This allowed us to distribute responsibilities, monitor what each person was working on, and identify incomplete tasks. When I implemented the campus map for Manoa Maintenance, I wanted to improve its user-friendliness by preventing reports that were marked as resolved from being displayed. Rather than implementing every possible feature at once, I could treat this improvement as a separate issue and build upon the existing functionality. 

<img src="../img/finalmap_m3.png" class="img-fluid rounded w-100">

I can use the robotics class example again as a way to use Issue Driven Project Management outside the realm of web application development. A team developing a robot could create separate issues for designing mechanical parts, programming sensors, wiring electronics, and testing functionality. If a component failed during testing, a new issue could be created to investigate the problem. This approach would improve organization, communication, and individual accountability while allowing the team to adapt to unexpected problems during the robot's development.

## Coding Standards

Coding standards are a set of rules that establish how source code should be written, formatted, and organized. Their purpose is to improve the readability, consistency, and maintainability of code.

Throughout ICS 314, I gained experience with coding standards using ESLint, a command line tool that analyzes source code to identify potential problems and rule violations. During several assignments, my application appeared to function just fine but still had ESLint errors. Initially, I questioned why these errors needed to be fixed if my application was already working as is. However, I learned that code being functional does not necessarily make it maintainable.

Coding standards are important in everyday systems that keep us safe. For example in safety-critical fields, coding standards enforce consistency and ensure compliance with regulations that have no room for tolerance or failure. In medical devices or automotive control systems, coding standards can prevent programming errors that can lead to serious consequences like human injury.

## Conclusion

ICS 314 taught me that software engineering goes beyond developing functional web applications. Configuration management helps maintain reliable systems, agile project management improves team collaboration, and coding standards ensures software quality. Although the specific technologies used in this class may change or be replaced over time, these fundamental principles will remain applicable going into the real-world.


#### Use of AI
I used ChatGPT for essay organization as well as checking for spelling and grammar errors.
