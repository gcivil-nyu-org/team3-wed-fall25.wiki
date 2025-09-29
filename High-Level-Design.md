## Sequence Diagram - Search for Buildings & Profiles

<img width="951" height="901" alt="Sequence Diagram drawio" src="https://github.com/user-attachments/assets/7ade8128-c4a8-4543-b5e7-c93e76f1f47e" />


## Deployment Diagram - With AWS
We chose not to use AWS Elastic Beanstalk for deploying the Django application because using EC2 gives us more direct control over the environment and allows us to run data crawler batch jobs with cron.    
Instead, we plan to build a deployment pipeline using Jenkins and use it as our CI/CD tool.    

<img width="900" height="636" alt="W4 - Deployment Diagram drawio (2)" src="https://github.com/user-attachments/assets/fefd5684-f8a4-4686-bfaa-4c107192c237" />
