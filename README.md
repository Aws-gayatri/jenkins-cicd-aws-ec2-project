# Jenkins CI/CD Pipeline on AWS EC2

## Project Overview
This project demonstrates Jenkins installation on AWS EC2 and creation of a basic CI/CD pipeline.

## Tools Used
- AWS EC2
- Ubuntu
- Jenkins
- Java
- Linux
- CI/CD Pipeline

## Steps Performed
1. Launched Ubuntu EC2 instance
2. Opened port 8080 in Security Group
3. Installed Java and Jenkins
4. Started Jenkins service
5. Accessed Jenkins using Public IP
6. Created Jenkins admin user
7. Created first freestyle Jenkins job
8. Created pipeline job with Build, Test and Deploy stages
9. Verified successful console output

## Pipeline Stages
- Build
- Test
- Deploy

## Jenkins Pipeline Script
```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }
}
Output

The pipeline executed successfully with the message:
Finished: SUCCESS
