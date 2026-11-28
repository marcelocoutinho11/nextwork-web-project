# Java Web App Deployment with AWS CI/CD

Welcome to this project combining Java web app development and AWS CI/CD tools!

<br>

## Table of Contents
- [Introduction](#introduction)
- [Technologies](#technologies)
- [Setup](#setup)
- [Contact](#contact)
- [Conclusion](#conclusion)

<br>

## Introduction
This project is used for an introduction to creating and deploying a Java-based web app using AWS, especially their CI/CD tools.

The deployment pipeline I'm building around the Java web app in this repository is invisible to the end-user, but makes a big impact by automating the software release processes.

- I am building this project to strengthen my practical DevOps and AWS skills through a complete, hands-on CI/CD workflow.
- Completing the pipeline will help me create a portfolio of cloud deployment experience and develop stronger habits around automation, testing, and release reliability.

<br>

## Technologies
Here’s what I’m using for this project:

- **Amazon EC2**: I'm developing my web app on Amazon EC2 virtual servers, so that software development and deployment happens entirely on the cloud.
- **VS Code**: For my IDE, I chose Visual Studio Code. It connects directly to my development EC2 instance, making it easy to edit code and manage files in the cloud.
- **GitHub**: All my web app code is stored and versioned in this GitHub repository.
- **[COMING SOON] AWS CodeArtifact**: Once it's rolled out, CodeArtifact will store my artifacts and dependencies, which is great for high availability and speeding up my project's build process.
- **[COMING SOON] AWS CodeBuild**: Once it's rolled out, CodeBuild will take over my build process. It'll compile the source code, run tests, and produce ready-to-deploy software packages automatically.
- **[COMING SOON] AWS CodeDeploy**: Once it's rolled out, CodeDeploy will automate my deployment process across EC2 instances.
- **[COMING SOON] AWS CodePipeline**: Once it's rolled out, CodePipeline will automate the entire process from GitHub to CodeDeploy, integrating build, test, and deployment steps into one efficient workflow.

One challenge was authenticating Git pushes from my development environment. The existing SSH remote did not have an authorized key, so I switched the repository remote to HTTPS and used a GitHub personal access token instead of a GitHub password. Another challenge was the original Java 8 and Maven 3.5 setup: the project now targets Java 25 LTS and is verified with a current Maven release.


<br>

## Setup
To get this project up and running on your local machine, follow these steps:

1. Clone the repository:
    ```bash
    git clone https://github.com/marcelocoutinho11/nextwork-web-project.git
    ```
2. Navigate to the project directory:
    ```bash
    cd nextwork-web-project
    ```
3. Confirm that Java 25 LTS and Maven 3.6.3 or newer are active:
    ```bash
    java -version
    mvn -version
    ```
4. Install dependencies and build the WAR:
    ```bash
    mvn verify
    ```

The packaged application is generated at `target/nextwork-web-project.war`.

### Troubleshooting

- **`release version 25 not supported`**: Set `JAVA_HOME` to a Java 25 JDK, update `PATH` to use that JDK's `bin` directory, and run `mvn -version` to confirm Maven sees it.
- **Maven plugin compatibility error**: Use Maven 3.6.3 or newer. This project uses recent compiler and WAR plugins that require a supported Maven version.
- **Git asks for a password**: GitHub does not accept account passwords for HTTPS Git operations. Use a personal access token or GitHub CLI browser authentication.
- **`src refspec ... does not match any`**: Confirm that your first commit exists with `git log --oneline`, and verify the branch name with `git branch --show-current`.
- **Push permission denied**: Confirm that `origin` points to your GitHub repository and that your SSH key or personal access token has access to it.

<br>

## Contact
If you have any questions or comments about the NextWork Web Project, please contact:

- **Cello**
- Email: [marcelocoutinho11@gmail.com](mailto:marcelocoutinho11@gmail.com)
- LinkedIn: [Marcelo Antonio Coutinho](https://www.linkedin.com/in/marcelo-antonio-coutinho-704a00242/)

<br>

## Conclusion
Thank you for exploring this project! I'll continue to build this pipeline and apply my learnings to future projects.

A big shoutout to **[NextWork](https://learn.nextwork.org/app)** for their project guide and support. [You can get started with this DevOps series project too by clicking here.](https://learn.nextwork.org/projects/aws-devops-vscode?track=high)
