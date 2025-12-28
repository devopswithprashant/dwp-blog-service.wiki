
## Overview


SDLC process & CI/CD pipeline for the Springboot blog backend api project to automates build, test, artifact publish (SNAPSHOT/RELEASE), maven based release mechanism, and environment-specific deployments. The Application is containerized, so that the final produced artifacts is a  Docker container image. Any new changes required for a release like JAR/Config/other files, all will be include in a docker image during the build & generated image to be published on Container Registry (AWS ECR). Only artifacts produced from a release tag are allowed to deploy to prod, and othercase artifacts like both SNAPSHOT or RELEASE versioned are allowed to deploy on nonprod env. All Deployment env is on Kubernetes Cluster. Non-prod (dev, QA, stage) environments are hosted on a single AWS EKS Cluster(separated by different K8's deployments & service workload in same cluster). Prod runs on an isolated EKS cluster in a separate VPC.


## Complete Tech stack
1. Application Code: Java, SpringBoot framework
1. Build tool: Maven
1. CI/CD Pipeline: GitHub Actions
1. Artifactory: JFrog
1. Version Control system: Git & GitLab
1. Deployment: Kubernetes (AWS EKS)
   1. Application: Shared AWS EKS cluster (nonprod), Dedicated separate AWS EKS cluster in separate VPC (prod)
   2. Database: Standalone shared RDS (nonprod), Dedicated separate RDS in separate VPC (prod)
1. Deployment process: Update the Manifest files of deployment which got the updated image tag, Connect to the Jumpserver of AWS EKS Cluster (CI runner → EC2), Apply the changes via kubetctl apply, then kubernetes will does the rest to release the new image without any downtime.
4. Process manager: Manages the process ID for the springboot application
5. Logging: (WIP) Enable log4j in application & implement ELK Stack
6. Monitoring: (In Future) Enable Infra monitoring







## SDLC Workflow
**Please note:** main branch is the protected branch, means no one can direct push except admin, PR is required to push change on main which also enforces code review. This is a basic flow for a release development:
1. Change Request Raised (Feature/Bug fixes).
1. Create a (feature or bugfix) Branch from source git ref or stable main branch.
1. Developer can start working on that new branch, this branch cannot have the release and prod deploy jobs otherwise all jobs are present.
1. Developer can commit their changes and it gets auto-deploy to DEV and QA env for runtime testing.
1. Once the changes finalized & also approved by the DEV & QA Lead that development & testing is complete, Afterwards DEV raise a PR from it's source branch to the main branch.
1. As soon as we raise the PR, a PR pipeline trigger which only compiles.
1. Code review should be happens on PR and multiple people should review the code.
    1. When the PR reject, then dev will look into it again and fix it.
    2. or When the PR approve, the changes will be auto-merge to the main branch.
1. Pipeline on main branch auto-trigger as soon as the changes merge, now this main branch pipeline will contains everything. These jobs will be auto-trigger sequentially: Build, test, snapshot publish, release, DEV & QA deploy, if any jobs failed then pipeline will not proceed further, but if it's all succeeded, then STAGE env deploy auto trigger and followed by the prod deploy job. 

That's how the changes has been pushed to the production env with almost negligible risk of unstable/corrupted/bug prone artifacts to be deploy on prod, because if any issues found it'll be caught in earlier stages like compilation, unittest, nonprod env, code review etc.




## CI/CD workflow (high level)
1. PR → pipeline runs: compile (only in Pull request event)
1. Maven Build 
   → Package JAR (mvn install -DskipTests)
   → Unit & Integration tests execution (mvn clean test)
   → Publish the produced maven artifacts such as jar into Jfrog Artifactory.
1. Docker Build 
   → build the docker image
   → publish the docker image on Container Registry (ECR)
1. Deployment to nonprod → Download CI snapshot jar into runner, SCPs artifact from runner to nonprod EC2 and triggers deploy script which will replace jar on target dir & restart the application. [visit here for check the sample run](https://gitlab.com/my-first-group5031428/blog-backend-restapi/-/pipelines/2079440170)
![Screenshot_2025-10-07_at_23.18.52](uploads/780c47e8e8d78a584543022aa6050b27/Screenshot_2025-10-07_at_23.18.52.png)
1. Release tag (only run on main branch) → Release job trigger on main branch pipeline, create the release tag & published release artifacts into artifactory; deploy job for DEV & QA is auto-trigger& manual trigger require for STAGE env, and at the end pipeline can able to deploys artifact to production environment. Prod deploy job also require manual trigger. [visit here for check the sample run](https://gitlab.com/my-first-group5031428/blog-backend-restapi/-/pipelines/2079446849)
![Screenshot_2025-10-07_at_23.13.34](uploads/c99fbc42742a5fd4bbe060ca59b86b3e/Screenshot_2025-10-07_at_23.13.34.png)
1. Post-deployment checks → health endpoint





## AWS Infrastructure Architecture
### Production High level overview
![Screenshot_2025-09-19_at_00.43.32](uploads/ef80a3983510ba2069b0d074cad6ab33/Screenshot_2025-09-19_at_00.43.32.png)

### Production Low level overview
![Screenshot_2025-10-07_at_21.52.53](uploads/093259396e9a033685586e5ad71e6425/Screenshot_2025-10-07_at_21.52.53.png)

### Non-Production High level overview
![Screenshot_2025-09-19_at_00.49.00](uploads/afd3b5c0d10c0f7a1f22947225e5eca3/Screenshot_2025-09-19_at_00.49.00.png)

### Non-Production Low level overview
![Screenshot_2025-10-07_at_21.50.00](uploads/0c5ad67a840fd769f90493294141d691/Screenshot_2025-10-07_at_21.50.00.png)



## Key concepts
1. Release/protected branch gating: Only pipeline runs triggered by a main (protected) branch may deploy to prod. Non-prod deployments run can achievable from non-protected branches too.
1. Nonprod layout (single EC2): multiple envs on same host, separated by directories and ports (e.g. /opt/apps/backend/dev → port 8080, /opt/apps/backend/qa → 8081, /opt/apps/backend/stage → 8082).
1. Prod layout: Isolated EC2 in separate VPC; only release artifact deployed to prod /opt/apps/backend/prod.



### Health checks & smoke tests
1. Uses URL healthcheck for readiness verification for the target env.
1. Post-deploy smoke test should verify a small API call and response shape.


### Security & network
1. SSH access restricted to CI runner IPs via Security Group / firewall.
1. Prod EC2 in separate VPC with stricter access and no direct admin access from nonprod networks.


### Improvements roadmap (DevOps)
1. Containerize backend (Docker → ECR) and deploy via ECS/Fargate for blue/green or rolling deployments.
1. Adopt IaC (Terraform) for EC2, Security Groups, and IAM.
1. Rollback strategy 
1. Enable logging in application & implement infra monitoring.


## More Readings & useful links
- [Visit here](https://gitlab.com/my-first-group5031428/blog-backend-restapi) for project codebase repository
- [Visit here](https://gitlab.com/my-first-group5031428/blog-backend-restapi/-/blob/main/README.md) for application documentation
- [Visit here](https://gitlab.com/my-first-group5031428/blog-backend-restapi/-/pipelines) for project pipeline dashboard

