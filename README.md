# DevOps Interview Questions ✨

You’ve got this! That Cloud/DevOps role you’re dreaming of is just around the corner. Stay prepared, stay confident, and don’t give up – every step brings you closer to success. ✨

---

## 1. Terraform

### Common Questions
1. How would you create a Terraform CI/CD pipeline for different environments?  
2. What resources have you created using Terraform? Explain using the STAR method.  
3. Why do we need modules? How do you get output values from a module? Have you used public or private modules?  
4. What will you do if a Terraform file gets corrupted?  
5. How does Terraform refresh work?  
6. What happens if you delete the Terraform state file? How can you recover it?  
7. Explain immutable vs mutable infrastructure.  
8. What is IaC (Infrastructure as Code) and its lifecycle?  
9. What does idempotent mean in Terraform? Give an example.  
10. What is configuration drift? How do you detect and correct it?  
11. How does Terraform handle dependencies between resources?  
12. Explain Terraform state and its importance.  
13. What are Terraform backends? Name a few types.  
14. How do you manage multiple environments in Terraform?  
15. How do you handle sensitive data like passwords or secrets in Terraform?  
16. Difference between `terraform plan` and `terraform apply`.  
17. Difference between local state and remote state.  
18. What are workspaces in Terraform? How are they useful?  
19. How do you upgrade Terraform modules safely?  
20. How do you roll back changes if a Terraform deployment fails?  
21. Explain the difference between `taint` and `destroy`.  
22. How do you version control Terraform code effectively?  
23. How can you test or validate Terraform configurations before applying them?  
24. Difference between `count` and `for_each`.  
25. Difference between dynamic blocks and `for_each` in Terraform.  
26. Explain the purpose of `depends_on` in Terraform.  

### Terraform Commands
```bash
terraform init                    # Install required plugins, initialize working directory
terraform init -upgrade           # Upgrade Terraform modules
terraform get                     # Download/update modules and dependencies
terraform plan                    # Generate execution plan
terraform apply                   # Apply changes to infrastructure
terraform apply -auto-approve     # Apply without prompting
terraform apply -replace=<resource_name> # Replace specific resource
terraform workspace new <name>    # Create new workspace
terraform workspace list          # List all workspaces
terraform workspace select <name> # Switch workspace
terraform workspace delete        # Delete a workspace
terraform import <resource>       # Import existing resource into state
terraform show                    # View current state
terraform destroy                 # Destroy infrastructure
terraform plan -destroy           # Preview destruction
terraform apply -destroy          # Destroy resources
terraform destroy -auto-approve  # Destroy without confirmation
terraform providers               # List installed providers
terraform version                 # Show Terraform version
terraform output                  # Show output variables
terraform apply -refresh=false    # Apply without refreshing state
terraform state rm <resource>     # Remove resource from state
terraform state pull              # Download current state
terraform state list              # List all resources
terraform validate                # Validate syntax/configuration
terraform fmt                     # Format configuration
terraform fmt -recursive          # Format all files recursively
terraform refresh                 # Sync Terraform state with real infrastructure
terraform graph                   # Visualize resource relationships
terraform state mv <current> <dest> # Move resource in state file
terraform state push               # Upload local state to remote backend
terraform providers mirror         # Mirror provider plugins locally
terraform providers lock           # Lock provider dependencies
terraform providers schema         # Display provider schema
terraform taint <resource>        # Mark resource as tainted
terraform untaint <resource>      # Remove taint from resource
```

## 2. CI/CD & Pipeline Interview Questions

### Pipeline Design & Strategy
27. Suppose there is a Java project. How would you design an end-to-end CI/CD pipeline? What stages and steps would you include?  
28. How do you design pipelines for multiple environments (dev, staging, prod)?  
29. How do you handle rollback if a deployment fails in a pipeline?  
30. How do you implement approval gates or manual intervention steps in a pipeline?  
31. Explain the difference between continuous integration, continuous delivery, and continuous deployment.  
32. How do you ensure pipeline idempotency and consistency across runs?  
33. How do you handle secrets and credentials in a CI/CD pipeline securely?  
34. How do you integrate automated testing (unit, integration, E2E) into a pipeline?  
35. How do you implement notifications and alerts for pipeline failures?  
36. How do you manage artifacts generated in a pipeline?  

### Jenkins Specific
37. How to migrate Jenkins users from one server to another?  
38. How do you run distributed builds on different nodes in Jenkins?  
39. Explain Jenkins pipelines: Declarative vs Scripted.  
40. How do you configure Jenkins to trigger pipelines automatically from Git commits?  
41. How do you manage plugins in Jenkins?  
42. How do you implement pipeline as code in Jenkins?  
43. How do you configure build agents (nodes) in Jenkins?  
44. How do you handle Jenkins pipeline failures and retries?  
45. How do you parameterize Jenkins jobs for dynamic builds?  
46. How do you integrate Jenkins with external tools like Docker, Kubernetes, or Terraform?  

### GitHub / GitLab Actions
47. How do you design a CI/CD pipeline using GitHub Actions or GitLab CI?  
48. How do you trigger pipelines based on events like push, pull request, or schedule?  
49. How do you manage secrets and environment variables in GitHub Actions?  
50. How do you handle artifacts and caching in GitHub Actions or GitLab CI?  
51. How do you implement parallel or matrix builds in GitHub Actions?  

### General CI/CD Concepts
52. What is blue-green deployment? How do you implement it in a pipeline?  
53. What is canary deployment? How is it different from rolling deployment?  
54. How do you monitor the health of a deployment pipeline?  
55. What are the best practices for CI/CD pipeline design?  
56. How do you handle versioning and tagging of builds?  

---

## 3. Security & Best Practices

### Version Control & Secrets Management
57. How do you restrict users from pushing passwords or sensitive information to version control systems?  
58. How do you mask passwords or secrets in Jenkins pipelines?  
59. How do you manage secrets securely in CI/CD pipelines?  
60. How do you rotate secrets and credentials safely?  

### Access Management & Authentication
61. What is the difference between an IAM role and an IAM policy?  
62. What is SAML and how is it used for authentication?  
63. How do you provide cross-account or cross-team user access securely?  
64. What are the best practices for managing users, roles, and permissions in CI/CD and infrastructure tools?  

### General Security Practices
65. How do you enforce security in Docker containers?  
66. How do you prevent configuration drift or unauthorized changes in infrastructure?  
67. How do you ensure compliance with security standards in pipelines and cloud infrastructure?  
68. What are the best practices for logging, monitoring, and auditing access to critical resources?  

---

## 4. Docker & Containerization

### General Docker Concepts
69. What is the difference between a container and an image?  
70. How do you containerize an application? Explain the steps with Dockerfile, creating an image, and pushing it.  
71. What is the default port for the Docker daemon?  
72. In a multi-stage Dockerfile, how do you pass things between stages?  
73. How do you create an image from a running container and save it as a zip file?  
74. If a Dockerfile exposes port 8080, can you run the container on port 8081 instead?  
75. What is the difference between CMD and ENTRYPOINT?  
76. How do you find stats or resource usage of running Docker containers?  
77. How do you remove stopped containers, unused images, and dangling volumes?  

### Dockerfile & Image Management
10. Write a Dockerfile for a Java project.  
11. How do you optimize a Dockerfile for smaller image size?  
12. What are volumes and bind mounts? How are they different?  
13. How do you manage environment variables in Docker containers?  
14. How do you handle persistent data in Docker containers?  
15. Explain the difference between docker build, docker run, docker commit, and docker push.  

### Advanced & Orchestration Concepts
16. How do you run multiple containers together?  
17. What is a Docker network, and how do you connect containers?  
18. How do you scale containers manually or automatically?  
19. How do you update a running container without downtime?  
20. How do you monitor Docker containers and log their output?  

---

## 5. Projects
1. Can you explain your projects in detail? What was your role and contribution?  
2. What approach or methodology did you follow to complete your projects?  
3. What challenges did you face during the project and how did you overcome them?  
4. What were the results or outcomes of your project?  
5. If you could improve your project, what would you do differently?  
6. What lessons did you learn from your project experience?  
7. How did you ensure quality, efficiency, or security in your project deliverables?  
8. How did you handle team collaboration, conflicts, or dependencies in your projects?  
9. Can you explain a technical problem you solved during your project?  
10. How did you measure success or performance of your project?  

---

## 6. Challenges
- Describe a critical system failure you handled. What happened and how did you resolve it?  
- Explain a conflict with a team member and how you resolved it.  
- Share a time you automated or improved a process. What approach did you take and what was the outcome?  
- Tell me about a challenging deadline you had to meet. How did you manage it?  
- Describe a situation where you had to learn a new technology quickly. How did you approach it?  
- Share an example of a mistake you made at work. How did you fix it and what did you learn?  
- Describe a time you had to take initiative beyond your assigned responsibilities.  
- How do you handle feedback or criticism in a professional environment?  
- Give an example of a time you had to coordinate with multiple teams or stakeholders.  
- Share a situation where you identified a risk or issue before it became critical.  

---

## 7. Linux & Scripting
- Swap partition in Linux?  
- Inode in Linux?  
- Bash script to monitor CPU, memory, disk every 10 mins.  
- How to create a user without a home directory?  
- How to find all log files if we don’t know the path, and write commands to find log files created in the last 7 days?  

---

## 8. Python, Terraform & Bash Coding Questions

### Python
- Write Python code to check if a number is even or odd.  
- Reverse a string.  
- Find the factorial of a number.  
- Find duplicates in a list.  
- Fibonacci sequence up to n terms.  

### Terraform
- Write Terraform code to create an EC2 instance with security groups.  
- Attach an EBS volume to an EC2 instance using Terraform.  
- Create an S3 bucket with versioning enabled.  
- Provision a VPC with subnets and route tables.  

### Bash Scripting
- Write a script to monitor CPU, memory, and disk usage every 10 mins.  
- Write a script to back up a directory and compress it as a zip file.  
- Script to find all log files created in the last 7 days.  
- Script to create a user without a home directory.  

---

## 9. AWS / Cloud Scenario-Based
- You have a web application experiencing sudden traffic spikes. How would you design the infrastructure to handle it automatically and cost-effectively?  
- Your EC2 instance keeps failing due to high CPU usage. How would you troubleshoot and resolve this issue?  
- You need to store large amounts of data with high durability and low cost. Which AWS service would you use and why?  
- You want to deploy a highly available application across multiple regions. How would you design it?  
- A client wants to migrate an on-premises database to AWS with minimal downtime. How would you approach this?  
- Your S3 bucket contains sensitive data. How would you secure it from unauthorized access?  
- You need to allow multiple AWS accounts to access a shared resource securely. How would you implement this?  
- Your Lambda function times out frequently. How would you optimize or redesign it to handle long-running tasks?  
- Your application logs need to be centralized, searchable, and monitored for errors. Which AWS services would you use?  
- A developer accidentally deleted production resources. How would you recover them and prevent future incidents?  

---

Thank you and all the best for your interview! Get in touch if you need any help ✨

