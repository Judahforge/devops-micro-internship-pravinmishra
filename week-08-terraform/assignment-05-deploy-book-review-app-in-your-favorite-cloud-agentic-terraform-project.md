# Capstone Assignment — Deploy the Book Review App Using Terraform and Claude Code Agentic AI

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Student Details

**Full Name:** Add your full name here  
**Cloud Platform:** AWS or Azure  
**GitHub Repository URL:** Add your repository URL here  
**Public Application URL / Load-Balancer DNS:** Add the public URL or DNS here

---

## Purpose

Deploy the Book Review App using Terraform on AWS or Azure in a secure, highly available, production-style three-tier architecture. Use Claude Code, specialized subagents, Terraform MCP, and validation hooks to support the engineering workflow while keeping all infrastructure-changing operations under human control.

---

# Task 0 — Prepare the Project and Agentic AI Environment

## Goal

Prepare the Book Review App project and configure the provided Claude Code Agentic AI starter kit with project context, specialized subagents, Terraform MCP, validation hooks, and safety guardrails.

## Evidence

### Screenshot 1 — Project `CLAUDE.md`

Add a screenshot of the project `CLAUDE.md` showing the three-tier architecture, security boundaries, Terraform requirements, and human-approval rules.

![Project `CLAUDE.md`](./screenshots/Capstone-Task0-CLAUDE-md.png)

---

### Screenshot 2 — Terraform Engineer Subagent

Add a screenshot showing the Terraform Engineer subagent configuration.

![Terraform Engineer Subagent](./screenshots/AS05-Capstone-Task0-Terraform-Engineer.png)

---

### Screenshot 3 — Architecture and Security Reviewer Subagent

Add a screenshot showing the Architecture and Security Reviewer subagent configuration.

![Architecture and Security Reviewer Subagent](./screenshots/AS05-Capstone-Task0-Security-Reviewer.png)

---

### Screenshot 4 — Terraform MCP Connection

Add a screenshot showing Terraform MCP connected and available.

![Terraform MCP Connection](./screenshots/AS05-Capstone-Task0-MCP-Connected.png)

---

### Screenshot 5 — Validation Hooks

Add a screenshot showing the configured Claude Code validation hooks.

![Validation Hooks](./screenshots/AS05-Capstone-Task0-Hooks.png)

---

# Task 1 — Design the Three-Tier Architecture

## Goal

Design the required secure, highly available three-tier architecture and create an architecture diagram before building the infrastructure.

The diagram must show:

- VPC or VNet
- Availability Zones or equivalent availability locations
- Six subnets
- Internet connectivity
- NAT or outbound design
- Public load balancer
- Web Tier
- Internal load balancer
- Application Tier
- Managed MySQL
- Read replica
- Main traffic flow

## Architecture Diagram

![Architecture Diagram](./screenshots/AS05-Capstone-Task1-Architecture-Diagram.png)

---

# Task 2 — Build the Terraform Networking and Security Layers

## Goal

Create the modular Terraform project and implement the network and security layers across the required public and private subnets.

## Evidence

### Screenshot 6 — Modular Terraform Project Structure

Add a screenshot showing the modular Terraform project structure.

![Modular Terraform Project Structure](./screenshots/AS05-Capstone-Task2-Project-Structure.png)

---

### Screenshot 7 — Six-Subnet Architecture

Add a screenshot showing the six-subnet architecture across two availability locations.

![Six-Subnet Architectur](./screenshots/AS05-Capstone-Task2-Six-Subnets.png)

---

### Screenshot 8 — Public and Private Tier Separation

Add a screenshot showing the public and private tier separation, including routing and security boundaries.

![Public and Private Tier Separation](./screenshots/AS05-Capstone-Task2-Tier-Separation.png)

---

# Task 3 — Build the Load-Balancing and Compute Layers

## Goal

Deploy the public and internal load balancers and the Web and Application compute resources required by the Book Review App.

## Evidence

### Screenshot 9 — Web and Application Compute

Add a screenshot showing the Web and Application compute resources in their required subnets.

![Web and Application Compute](./screenshots/AS05-Capstone-Task3-Compute-Resources.png)

---

### Screenshot 10 — Public Load Balancer

Add a screenshot showing the internet-facing public load balancer.

![Public Load Balancer](./screenshots/AS05-Capstone-Task3-Public-ALB.png)

---

### Screenshot 11 — Internal Load Balancer

Add a screenshot showing the private internal load balancer.

![Internal Load Balancer](./screenshots/AS05-Capstone-Task3-Internal-ALB.png)

---

### Screenshot 12 — Healthy Targets

Add a screenshot showing healthy target groups or backend pools.

![Healthy Targets](./screenshots/AS05-Capstone-Task3-Target-Groups-Code.png)

---

# Task 4 — Build the Managed MySQL Database Layer

## Goal

Deploy a private, highly available managed MySQL database with a read replica and restrict database connectivity to the Application Tier.

## Evidence

### Screenshot 13 — Managed MySQL Database

Add a screenshot showing the managed MySQL database deployment.

![Managed MySQL Database](./screenshots/AS05-Capstone-Task4-Managed-MySQL.png)

---

### Screenshot 14 — High Availability

Add a screenshot showing the Multi-AZ or high-availability configuration.

![High Availability](./screenshots/AS05-Capstone-Task4-High-Availability.png)

---

### Screenshot 15 — Read Replica

Add a screenshot showing the read replica configuration.

![Read Replica](./screenshots/AS05-Capstone-Task4-Read-Replica.png)

---

### Screenshot 16 — Private Database Access

Add a screenshot showing that the database is private and accepts MySQL traffic only from the Application Tier.

![Private Database Access](./screenshots/AS05-Capstone-Task4-Private-Access.png)

---

# Task 5 — Validate, Review, and Apply the Terraform Configuration

## Goal

Validate the Terraform configuration, review the execution plan using both Agentic AI and human judgment, and apply the infrastructure changes only after all required checks pass.

## Evidence

### Screenshot 17 — Terraform Validation

Add a screenshot showing successful `terraform validate` output.

![Terraform Validation](./screenshots/AS05-Capstone-Task5-Terraform-Validate.png)

---

### Screenshot 18 — Terraform Plan

Add a screenshot showing the Terraform plan output.

![Terraform Plan](./screenshots/AS05-Capstone-Task5-Terraform-Plan.png)

---

### Screenshot 19 — Terraform Apply

Add a screenshot showing successful `terraform apply` completion.

![Terraform Apply](./screenshots/AS05-Capstone-Task5-Terraform-Apply.png)

---

# Task 6 — Deploy and Configure the Book Review Application

## Goal

Deploy and configure the Book Review App across the Web, Application, and Database tiers and verify the complete application functionality.

## Evidence

### Screenshot 20 — Homepage

Add a screenshot showing the Book Review App homepage through the public endpoint.

![ Homepage](./screenshots/AS05-Capstone-Task6-Homepage.png)

---

### Screenshot 21 — Login or Authentication

Add a screenshot showing successful login or authentication.

![Login or Authentication](./screenshots/AS05-Capstone-Task6-Login.png)

---

### Screenshot 22 — Book Data

Add a screenshot showing the book listing or book details.

![Book Data](./screenshots/AS05-Capstone-Task6-Book-Data.png)

---

### Screenshot 23 — Review Functionality

Add a screenshot showing the review functionality working successfully.

![Review Functionality](./screenshots/AS05-Capstone-Task6-Review.png)

---

### Screenshot 24 — Backend or API Evidence

Add a screenshot showing that the backend or API is working successfully.

![Backend or API Evidence](./screenshots/AS05-Capstone-Task6-API.png)

---

### Screenshot 25 — Database Reads and Writes

Add a screenshot showing successful database reads and writes.

![Database Reads and Writes](./screenshots/AS05-Capstone-Task6-Database.png)

## Public Application URL

**Public Application URL / DNS:** (http://book-review-dev-pub-alb-16847811.us-east-1.elb.amazonaws.com)

---

# Task 7 — Demonstrate the Agentic AI Workflow

## Goal

Demonstrate how Claude Code assisted with Terraform generation, architecture and security review, and evidence-based troubleshooting while infrastructure-changing decisions remained under human control.

You do not need to submit your complete Claude Code conversation history. Include only focused evidence.

## Evidence

### Screenshot 26 — AI-Assisted Terraform Generation

Add a screenshot showing one useful example of AI-assisted Terraform generation or improvement.

![AI-Assisted Terraform Generation](./screenshots)

---

### Screenshot 27 — Architecture or Security Review

Add a screenshot showing one structured architecture or security review result.

Add your screenshot here.

---

### Screenshot 28 — AI-Assisted Troubleshooting

Add a screenshot showing one AI-assisted troubleshooting interaction based on collected evidence.

Add your screenshot here.

---

# Task 8 — Complete the Final Architecture Review

## Goal

Review the completed infrastructure against the original capstone requirements and resolve significant architecture, security, reliability, and cost issues.

Confirm that the final review covers:

- Tier separation
- Availability
- Public exposure
- Routing
- Security rules
- Load balancing
- Database privacy
- Secrets
- Terraform quality
- Module structure
- Reliability
- Obvious cost risks

Use Screenshot 27 as the focused evidence for the structured architecture or security review.

---

# Task 9 — Answer the Reflection Questions

## Goal

Reflect on the architecture, Terraform implementation, and Agentic AI workflow. Answer each question briefly in your own words.

## Architecture

### 1. Why did you separate the Web, Application, and Database tiers?

I separated the application into three tiers to improve security, scalability, and maintainability. The Web Tier handles user requests, the Application Tier processes business logic, and the Database Tier stores application data. This separation also makes it easier to manage and troubleshoot each component independently.

### 2. Why is the Application Tier private?

The Application Tier is private to prevent direct access from the internet. Requests reach it through the internal Application Load Balancer, which provides a controlled communication path between the Web Tier and the backend.

### 3. Why is MySQL private?

MySQL is private because the database should not be directly accessible from the internet. Only authorized application resources should be able to communicate with it through the appropriate security group rules. This reduces the database's exposure to unauthorized access.

### 4. Why are multiple Availability Zones used?

Multiple Availability Zones improve availability and fault tolerance. If one Availability Zone experiences a failure, resources in another zone can continue supporting the application, reducing the risk of a complete service outage.

### 5. What is the difference between Multi-AZ/high availability and a read replica?

Multi-AZ is mainly designed for high availability. It maintains a standby database in another Availability Zone that can take over during a failure. A read replica maintains a separate copy of the database primarily to handle read traffic and improve read scalability. Multi-AZ focuses on availability, while read replicas focus on read performance and scalability.

## Terraform

### 6. How did you divide your Terraform into modules?

I divided the Terraform configuration into reusable modules based on infrastructure responsibilities. This allowed me to manage networking, security, compute resources, load balancing, and database resources separately instead of keeping everything in one large configuration. It also made the infrastructure easier to maintain and understand.

### 7. How do the modules communicate through variables and outputs?

Modules communicate through input variables and outputs. A module receives values such as subnet IDs, VPC IDs, and security group IDs through variables. It can then expose resource information through outputs for other modules to use. This creates a connection between modules without tightly coupling their configurations.

### 8. What did you specifically check in `terraform plan`?

I checked which resources Terraform intended to create, update, or destroy before applying changes. I also reviewed resource dependencies, security group rules, subnet configurations, load balancer settings, database exposure, and whether the planned changes matched the intended architecture. This helped me identify potentially unwanted infrastructure changes before deployment.

## Agentic AI

### 9. What was the purpose of `CLAUDE.md`?

CLAUDE.md provided Claude Code with project-specific instructions and context. It helped Claude understand the project's architecture, coding conventions, Terraform structure, and development requirements so that its suggestions remained relevant to the project.

### 10. What work did the Terraform Engineer subagent perform?

The Terraform Engineer subagent focused on the infrastructure code. It helped review the Terraform configuration, identify possible improvements, and provide recommendations around reusable modules, variables, outputs, and infrastructure maintainability. Its suggestions were reviewed before implementation. 

### 11. What did the Architecture and Security Reviewer identify?

The Architecture and Security Reviewer examined the infrastructure design, communication between tiers, security boundaries, database exposure, and availability. It helped highlight areas that required attention, particularly ensuring that the Application and Database Tiers remained private and that access between resources was properly controlled.

### 12. Why did you use Terraform MCP instead of relying only on Claude's existing Terraform knowledge?

I used Terraform MCP to give Claude access to more relevant Terraform documentation and structured information. This helped reduce reliance on general model knowledge and made it easier to verify Terraform resources, arguments, and configuration recommendations against documented information.

### 13. What was the purpose of your validation hooks?

The validation hooks helped automate checks during the development workflow. They were intended to catch potential configuration or code issues early, maintain consistency, and reduce the possibility of introducing errors before changes were reviewed or deployed.

### 14. Describe one real issue Claude helped you troubleshoot.

I encountered a problem submitting reviews in my Book Review application. The browser initially received a 301 redirect because the frontend Nginx configuration did not handle the /reviews endpoint directly. After inspecting the request and response headers, I added an exact-match Nginx location to forward the request to the internal Application Load Balancer. The next error was caused by an expired JWT, which I resolved by logging in again. The review submission then worked successfully.

### 15. Describe one recommendation you reviewed, modified, or rejected instead of accepting blindly.

I reviewed the recommendation to make the frontend communicate directly with the internal Application Load Balancer. I did not use that approach because the internal load balancer is not publicly accessible from a user's browser. Instead, I kept the frontend configured to use the public Application Load Balancer and used frontend Nginx to forward API requests internally. This maintained the intended network separation and allowed the browser to communicate through the public endpoint.

---

# Task 10 — Publish the Mandatory LinkedIn Post

## Goal

Publish a LinkedIn post describing the capstone, the technical work completed, the Agentic AI workflow, and the lessons learned.

Write the post in your own words, include at least one project image or other proof, and ensure that it can be viewed by the submission reviewer.

## LinkedIn Post URL

**LinkedIn Post URL:** Add your LinkedIn post URL here

---

# Submission Instructions

- Complete Tasks 0–10 in sequence.
- Include all Screenshots 1–28 exactly as specified.
- Ensure that your full name is visible in the required screenshots.
- Include the selected cloud platform.
- Include the completed architecture diagram.
- Include the modular Terraform project structure.
- Include the working public application URL or public load-balancer DNS.
- Include all required Agentic AI workflow evidence.
- Answer all 15 reflection questions briefly in your own words.
- Include the published LinkedIn post URL.
- Do not expose cloud credentials, database passwords, SSH private keys, JWT secrets, access tokens, account IDs, Terraform state containing sensitive values, or other confidential information.
- Review all screenshots and project files carefully before submitting through GitHub.

---

# Completion Checklist

- [ ] Selected AWS or Azure
- [ ] Added and reviewed the Agentic AI starter files
- [ ] Configured `CLAUDE.md`
- [ ] Configured the Terraform Engineer subagent
- [ ] Configured the Architecture and Security Reviewer subagent
- [ ] Connected Terraform MCP
- [ ] Configured validation hooks and safety guardrails
- [ ] Created the architecture diagram
- [ ] Created the six-subnet design
- [ ] Configured public Web Tier routing
- [ ] Kept the Application Tier private
- [ ] Kept the Database Tier private
- [ ] Configured tier-specific Security Groups or NSGs
- [ ] Restricted backend port `3001`
- [ ] Restricted MySQL port `3306` to the Application Tier
- [ ] Created the public load balancer
- [ ] Created the internal load balancer
- [ ] Configured listeners and health checks
- [ ] Deployed the Web Tier compute resources
- [ ] Deployed the private Application Tier compute resources
- [ ] Provisioned private managed MySQL
- [ ] Configured Multi-AZ or high availability
- [ ] Configured a read replica
- [ ] Created the modular Terraform project
- [ ] Used variables, outputs, and module dependencies
- [ ] Used current Terraform documentation through MCP
- [ ] Used hooks for deterministic validation
- [ ] Completed `terraform fmt`
- [ ] Completed `terraform validate`
- [ ] Reviewed `terraform plan`
- [ ] Completed the Terraform Engineer review
- [ ] Completed the Architecture and Security review
- [ ] Applied the infrastructure only after human approval
- [ ] Deployed and configured the backend
- [ ] Deployed and configured the frontend
- [ ] Configured Nginx where required
- [ ] Configured the internal backend endpoint
- [ ] Configured the public frontend endpoint
- [ ] Verified the homepage
- [ ] Verified login or authentication
- [ ] Verified book data
- [ ] Verified review functionality
- [ ] Verified the backend API
- [ ] Verified database reads and writes
- [ ] Verified healthy load-balancer targets
- [ ] Included AI-assisted Terraform generation evidence
- [ ] Included one architecture or security review
- [ ] Included one AI-assisted troubleshooting example
- [ ] Completed the final architecture review
- [ ] Answered all 15 reflection questions
- [ ] Published the mandatory LinkedIn post
- [ ] Added the LinkedIn post URL
- [ ] Captured all 28 required screenshots
- [ ] Confirmed that my full name is visible in the required screenshots
- [ ] Checked that no secrets or sensitive information are exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory), focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations through hands-on experience.

---

## Resources

- Book Review App Repository: [https://github.com/pravinmishraaws/book-review-app](https://github.com/pravinmishraaws/book-review-app)
- DMI Official Website: [https://dmi.pravinmishra.com](https://dmi.pravinmishra.com)
- University: [https://university.pravinmishra.com](https://university.pravinmishra.com)
- Discord Community: [https://discord.pravinmishra.com](https://discord.pravinmishra.com)
- Blog: [https://dmi.pravinmishra.com/blog](https://dmi.pravinmishra.com/blog)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra on LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory on LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
