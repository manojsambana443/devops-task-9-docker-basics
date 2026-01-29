# Task 9 – Docker Basics: Containerizing an Application

## Objective
To understand Docker fundamentals by containerizing a simple Python application.

## Application
A basic Flask web application that displays a message in the browser.

## Steps Performed
1. Installed Docker and verified setup
2. Created a simple Python Flask app
3. Wrote a Dockerfile
4. Built Docker image
5. Ran container and exposed port 5000
6. Verified application in browser

## Docker Commands Used
- docker build -t docker-task-9 .
- docker run -d -p 5000:5000 docker-task-9
- docker ps

## Output
Application runs successfully inside a Docker container.

