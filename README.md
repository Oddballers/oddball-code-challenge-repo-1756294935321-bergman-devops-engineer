# oddball-code-challenge-repo-1756294935321-bergman-devops-engineer

# Coding Challenge

## Problem Description
Hello Josh! As a DevOps Engineer, you are tasked with improving the CI/CD pipeline for a federal program aimed at enhancing the daily lives of millions of Americans. Your goal is to create a simple CI/CD pipeline that deploys a sample application to an AWS environment using Terraform and GitHub Actions. This challenge will assess your ability to create and support CI/CD scripts, work with AWS services, and implement best practices for deployment automation.

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Triggers on push to the main branch.
   - Executes Terraform commands to provision infrastructure.
   - Deploys a Docker container to AWS ECS.
   - Makes use of AWS services like S3 for storing any build artifacts and RDS for database provisioning.

2. **Terraform Configuration**: You will need to create Terraform scripts that:
   - Define the necessary AWS resources: ECS cluster, service, task definition, S3 bucket, and RDS instance.
   - Include variables for configuration (e.g., region, instance type).

3. **Ansible Playbook**: Write a simple Ansible playbook that:
   - Installs necessary packages on the ECS container that will be deployed.
   - Configures the environment variables for connecting to the RDS instance.

4. **Documentation**: Document the steps to set up and run the CI/CD pipeline, including how to configure AWS credentials.

## Technical Specifications
- **Languages**: Terraform, YAML (for GitHub Actions), Ansible
- **AWS Services**: ECS, S3, RDS
- **GitHub Actions**: Create a `.github/workflows/main.yml` file
- **Terraform**: Create a `main.tf` and `variables.tf` file in a `terraform/` directory
- **Ansible**: Create a playbook in an `ansible/` directory

## Evaluation Criteria
Your submission will be evaluated based on the following criteria:
- **Functionality**: Does the CI/CD pipeline successfully provision and deploy the application?
- **Code Quality**: Is the Terraform and Ansible code well-structured and readable? Are best practices followed?
- **Completeness**: Are all requirements met, including documentation?
- **Error Handling**: Are appropriate error handling and logging included in the scripts?
- **Security**: Are security best practices considered, such as minimizing IAM permissions?

## Submission Instructions
1. Create a new GitHub repository for your solution.
2. Add the necessary files and folders as described in the challenge.
3. Ensure that your GitHub Actions workflow runs successfully.
4. Document your setup and any assumptions made in a `README.md` file.
5. Submit the link to your GitHub repository.

**Dev Container Setup**  
This challenge includes a `.devcontainer` folder with all necessary configuration. To get started, open the repository in VS Code and use the "Reopen in Container" option. The environment supports npm and bun for building and running the app.

## Sample Code Files
Here are some starter code files with intentional bugs for you to work with:

### `terraform/main.tf`
```hcl
provider "aws" {
  region = var.region
}

resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-app-bucket-${random_string.unique_suffix.result}"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "my-app-cluster"
}

resource "aws_ecs_task_definition" "app_task" {
  family                   = "my-app"
  requires_compatibilities = ["FARGATE"]
  network_mode            = "awsvpc"
  
  container_definitions = jsonencode([{
    name      = "my-app-container"
    image     = "mydockerimage:latest"
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 80
      hostPort      = 80
    }]
  }])
}

resource "aws_ecs_service" "app_service" {
  name            = "my-app-service"
  cluster         = aws_ecs_cluster.app_cluster.id
  task_definition = aws_ecs_task_definition.app_task.arn
  desired_count   = 1
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = [aws_subnet.subnet.id]
    security_groups  = [aws_security_group.sg.id]
    assign_public_ip = true
  }
}

resource "random_string" "unique_suffix" {
  length  = 6
  special = false
}
```

### `terraform/variables.tf`
```hcl
variable "region" {
  description = "The AWS region to deploy to"
  type        = string
  default     = "us-east-1"
}
```

### `ansible/playbook.yml`
```yaml
---
- name: Configure application environment
  hosts: localhost
  tasks:
    - name: Install necessary packages
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - nginx
        - curl
        - python3

    - name: Configure environment variables
      lineinfile:
        path: /etc/environment
        line: "DB_HOST={{ db_host }}"
```

### `main.yml` (GitHub Actions Workflow)
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Terraform
      uses: hashicorp/setup-terraform@v1
      with:
        terraform_version: 1.0.0

    - name: Terraform Init
      run: terraform init

    - name: Terraform Apply
      run: terraform apply -auto-approve

    - name: Deploy Docker Container
      run: |
        # Command to deploy Docker container to ECS
        echo "Deploying Docker container..."
```

Feel free to modify and fix the provided code as you implement the CI/CD pipeline for your challenge! Good luck!