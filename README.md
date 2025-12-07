# maven-basics-training-project
This repository includes the basic Maven project I practiced while learning how Maven works. It covers the fundamental build lifecycle commands, project structure, and how Maven compiles, packages, and manages Java applications.

This project is a basic Maven application created during the initial training session to understand how Maven works, how a project is structured, and how dependencies and build phases are managed. It serves as an introduction to using Maven as a build automation and project management tool.

Project Purpose

This project was created to learn:

How to create a Maven project from scratch

The purpose of the pom.xml file

Maven directory structure (src/main/java, src/test/java)

How Maven compiles, packages, and manages dependencies

How to run Maven lifecycle commands such as clean, compile, package, and install

Project Structure
FirstMavenProject/
 ├── src/main/java/         → Application source code
 ├── src/main/resources/    → Resource files (if any)
 ├── src/test/java/         → Unit tests
 ├── pom.xml                → Maven configuration and dependencies
 └── README.md              → Project documentation

Technologies Used

Java

Maven

How to Build the Project
1. Compile the project
mvn compile

2. Package the project (creates a JAR in /target)
mvn package

3. Install to local Maven repository
mvn install

What You Learn From This Project

Understanding the role of Maven in Java application development

How the pom.xml controls dependencies and plugins

How Maven standardizes project structure

How a simple Java project is compiled and packaged using Maven

Notes

This project is meant for basic Maven practice.

You can extend it by adding dependencies, plugins, or sample Java classes.
