# What is Jenkins?
- Open-source  automation server
- Mainly used for Continuous Integration (CI) & Continuous Delivery (CD)
- Helps automate building, testing, and deploying code

# Why use Jenkins
- Automation: automate tasks, less efforts, avoid human errors
- Integration: continuously integrate with new code
- Extensibility: many plugins to support different platforms or tools
- Open-source

# Jenkins Architecture
![image](https://github.com/sonyynosification/bkit-kb/assets/10216111/88d2d216-4d37-4fb8-84fe-e20c065085b3)

## Jenkins master
- Serve as Jenkins admin UI
- Distribute build jobs to agents
- Monitor agents
## Agent:
- Machine that execute the job: build, test, deploy,...
- Report results back to master
## Executor:
- A "computational resource" for running a build
- Example: if an agent has 2 executors, it can run 2 build jobs simultaneously

# Setting up Jenkins
## Naive approach
This approach aims to setup Jenkins to work quickly

![image](https://github.com/sonyynosification/bkit-kb/assets/10216111/b53cc717-6e05-45fb-b2e7-61b91810a87f)

- Master & Agent: use a server to run the Jenkins master. E.g: we run the Jenkins JAR on EC2 machine
- Executor: use the above server also as executors. Build jobs will be executed right on this server
- Tools: to build, test and deploy, the tools are installed directly on server. Operators with access will remote control to the server and manually install. E.g: Java, Maven, Docker, kubectl, AWS CLI...
### Pros
- Quick and simple to setup
- Minimize resource usage
- Build speed can be improved due to pre-installed tools and cached data after builds ( e.g: maven cache, docker cache)
### Cons
- Difficult to scale
- Single Point of Failure

## A K8S based setup
This setup leverage K8S environment to setup Jenkins pipeline smoothly

![image](https://github.com/sonyynosification/bkit-kb/assets/10216111/02500d6b-0019-4972-b587-497a95410107)

- Master: deploy to K8S using container or using Helm Chart
- Agent: using `kubernetes` agent in *Jenkinsfile*. `kubernetes` agent will specify the container(s) of the pod, and create the deployment for Agent during build execution
- Tools: The agent will need to install the tools manually, either by pre-installed in the image or using the `tools` declaration
### Pros
- Easy to scale
- Configurations could be reused
### Cons
- Very complex to beginners

# Pipelines
- Structure your deployment into stages
- Each stages contains many steps
- Builds can be retried from a specific stage
## Types of pipelines
### Declarative pipelines
- Using Pipeline DSL syntax
```
pipeline {
    agent any  // This means the build can run on any available agent

    tools {
        // Define tools, for example:
        // maven 'Maven 3.6.0'
    }

    environment {
        // Define environment variables, for example:
        // MY_ENV_VAR = 'Some Value'
    }

    stages {
        stage('Build') {
            steps {
                // Define build steps, for example:
                // sh 'make'
            }
        }

        stage('Test') {
            steps {
                // Define test steps, for example:
                // sh 'make test'
            }
            post {
                always {
                    // Actions to perform after this stage, regardless of its completion status
                    // For example, archiving test results
                }
                success {
                    // Actions to perform only when the stage completes successfully
                }
                failure {
                    // Actions to perform only when the stage fails
                }
            }
        }

        // You can define more stages as needed
    }

    post {
        always {
            // Actions to perform after all stages, regardless of their completion status
        }
        success {
            // Actions to perform only when all stages complete successfully
        }
        failure {
            // Actions to perform only when any stage fails
        }
    }
}
```
### Scripted pipelines
- Use Groovy scripting
- Starts with a `node` block
```
node {
    def myVar

    stage('Checkout') {
        checkout scm
    }

    stage('Build') {
        myVar = 'Some value'
        sh 'make'
    }

    stage('Test') {
        if (someCondition) {
            sh 'make test'
        } else {
            echo 'Skipping tests'
        }
    }
}

```
## Pipeline best practices
- Jenkinsfile should be managed with SCM
- 

# Integrations
## SCM
### Pull source code
- To pull source code from a private repository, an SCM credentials should be setup in Jenkins web UI
- Use the specified credentials to clone repository
### Build triggers
- For most SCM, there will be triggers for source code related events
- Setup the SCM webhooks with the URL of Jenkins SCM hook

## Notifications
### Send build results via Slack
- Authenticate Jenkins to Slack to allow Jenkins posting data 
