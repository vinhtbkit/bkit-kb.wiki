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
## Simple approach
This approach aims to setup Jenkins to work quickly



