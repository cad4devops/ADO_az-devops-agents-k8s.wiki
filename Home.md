# Azure DevOps Self-Hosted Agents on Kubernetes

Welcome to the setup guide for deploying **scalable, cost-efficient Azure DevOps self-hosted agents** on Kubernetes. This wiki walks you through importing the [ADO_az-devops-agents-k8s](https://github.com/cad4devops/ADO_az-devops-agents-k8s) repository into Azure DevOps and running the automated bootstrap process.

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step 1: Import Repository to Azure DevOps](#step-1-import-repository-to-azure-devops)
4. [Step 2: Configure Docker Environment](#step-2-configure-docker-environment)
5. [Step 3: Create Azure DevOps PAT](#step-3-create-azure-devops-pat)
6. [Step 4: Run the Bootstrap Script](#step-4-run-the-bootstrap-script)
7. [Step 5: Monitor Script Execution](#step-5-monitor-script-execution)
8. [Step 6: Complete Azure DevOps Setup](#step-6-complete-azure-devops-setup)
9. [Step 7: Run Build Docker Images Pipeline](#step-7-run-build-docker-images-pipeline)
10. [Step 8: Deploy Agents with Helm Pipeline](#step-8-deploy-agents-with-helm-pipeline)
11. [Step 9: Verify Working System](#step-9-verify-working-system)
12. [Autoscaling](#autoscaling)
13. [Troubleshooting](#troubleshooting)

---

## Overview

This solution provides:

| Feature | Description |
|---------|-------------|
| **Production-ready Docker images** | Linux, Windows, and Docker-in-Docker (DinD) scenarios |
| **Helm charts** | Deploy and manage agent pools declaratively |
| **KEDA auto-scaling** | Scale based on real ADO pipeline queue depth |
| **Infrastructure as Code** | Bicep examples for container registry provisioning |
| **Automation scripts** | Simplify local builds, image pushes, and deployment |

### Architecture

```
Azure DevOps            KEDA (optional)        Kubernetes Cluster
─────────────           ───────────────        ──────────────────
 Pipelines  ────┐       Watch Queue Length ──► ScaledObject (KEDA)
                │                                    │
  Requests Pool ┴──►  Agent Deployment ◄─────────────┘
                          (Linux / Windows / DinD pods)
                            │  Secret (AZP_URL, AZP_TOKEN, AZP_POOL)
                            │  Mounted Docker socket (optional)
```

---

## Prerequisites

Before starting, ensure you have:

- [ ] **Azure subscription** with permissions to create resources (AKS, ACR)
- [ ] **Azure DevOps organization** with project creation permissions
- [ ] **Azure CLI** (`az`) installed and authenticated
- [ ] **PowerShell 7+** (pwsh) installed
- [ ] **Docker Desktop** (if building images locally) or use `-BuildInPipeline` flag
- [ ] **kubectl** and **Helm** installed

---

## Step 1: Import Repository to Azure DevOps

Import the GitHub repository into your Azure DevOps organization to get all the pipelines, scripts, and Helm charts.

1. Navigate to your Azure DevOps project → **Repos** → **Import repository**
2. Enter the repository URL:

   ```text
   https://github.com/cad4devops/ADO_az-devops-agents-k8s.git
   ```

3. Click **Import** to begin the process

> **Screenshot:** Import repository dialog showing the GitHub URL being imported into Azure DevOps

<img alt="Import repository dialog in Azure DevOps with GitHub URL" src="https://github.com/user-attachments/assets/00ba127d-b6c6-405f-ab03-89646b895e0a" />

---

## Step 2: Configure Docker Environment

You have two options for building the agent Docker images:

### Option A: Build Locally with Docker Desktop (Recommended for Development)

If running locally, ensure Docker Desktop is running and configured for Windows containers:

> **Screenshot:** Docker Desktop running with Windows containers enabled

<img alt="Docker Desktop running showing system resources and container status" src="https://github.com/user-attachments/assets/5a395e6e-0bae-4382-9b36-9ea3899336a5" />

**Pre-pull Windows base images** to speed up builds (this can take 15-30 minutes):

```powershell
# Pre-pull Windows Server Core images for faster builds
docker pull mcr.microsoft.com/windows/servercore:ltsc2025
docker pull mcr.microsoft.com/windows/servercore:ltsc2022
docker pull mcr.microsoft.com/windows/servercore:ltsc2019
```

> **Screenshot:** PowerShell window showing successful Docker image pulls

<img alt="PowerShell terminal showing docker pull commands completing successfully" src="https://github.com/user-attachments/assets/428a353b-1b2a-4f44-ad3b-69feb22cc4ef" />

### Option B: Build in Pipeline (Recommended for Production)

Skip local Docker builds by using the `-BuildInPipeline` switch. This approach:

- Avoids Docker Desktop installation requirements
- Builds images in Azure DevOps pipelines
- Better suited for CI/CD workflows

> **Screenshot:** Bootstrap command with `-BuildInPipeline` flag enabled

<img alt="Bootstrap script parameters showing BuildInPipeline switch enabled" src="https://github.com/user-attachments/assets/f69263b3-bca1-4841-abf6-358b805cb822" />

After bootstrap completes, run the **Weekly Agent Images Refresh** pipeline to build the Docker images:

> **Screenshot:** Weekly refresh pipeline in Azure DevOps ready to run

<img alt="Azure DevOps pipeline run dialog for weekly-agent-images-refresh pipeline" src="https://github.com/user-attachments/assets/1562cf88-9f3e-4c9c-8c2f-ab058c6e162c" />

The pipeline also generates a **Tooling Report** wiki page documenting the installed tools in each image:

> **Screenshot:** Generated tooling report showing installed software versions

<img alt="Wiki page showing tooling report with installed software versions in agent images" src="https://github.com/user-attachments/assets/4a0a5fee-abec-4124-8286-758de6548d3d" />

---

## Step 3: Create Azure DevOps PAT

The bootstrap script requires an Azure DevOps Personal Access Token (PAT) with specific permissions.

### Required PAT Scopes

| Scope | Permission | Purpose |
|-------|------------|---------|
| **Agent Pools** | Read, Manage | Query and create agent pools |
| **Build** | Read, Execute | Trigger pipeline runs |
| **Code** | Read | Access repository information |
| **Variable Groups** | Read, Create, Manage | Create/update variable groups with secrets |
| **Secure Files** | Read, Create, Manage | Upload kubeconfig files |

### Set the Environment Variable

```powershell
# Option 1: Set directly in PowerShell session
$env:AZDO_PAT = 'your-actual-pat-token-here'

# Option 2: Use .env file (recommended for persistence)
# Copy .env.example to .env and update with your PAT
cp .env.example .env
# Edit .env file: AZDO_PAT=your-actual-pat-token-here
```

> ⚠️ **Security Note:** Never commit your PAT to source control. The script validates the PAT and will reject placeholder values like `your-pat-token-here`.

---

## Step 4: Run the Bootstrap Script

The `bootstrap-and-build.ps1` script performs end-to-end onboarding:

1. ✅ Deploy infrastructure (AKS, ACR) via Bicep
2. ✅ Build and push agent Docker images
3. ✅ Render pipeline templates
4. ✅ Provision Azure DevOps resources (variable groups, secure files, pipelines)

### Clone and Navigate to Repository

> **Screenshot:** Visual Studio Code with repository cloned locally

<img alt="VS Code showing cloned repository in Explorer panel" src="https://github.com/user-attachments/assets/d4eeb2b2-951e-44d7-9145-240582598910" />

> **Screenshot:** Terminal ready to run bootstrap script

<img alt="PowerShell terminal in VS Code ready to execute bootstrap script" src="https://github.com/user-attachments/assets/7efc0f99-c3e7-4dca-916b-e334a9819249" />

### Bootstrap Command Syntax

```powershell
# Full local build with Windows DinD support
.\bootstrap-and-build.ps1 `
  -InstanceNumber <number> `
  -Location <azure-region> `
  -ADOCollectionName <org> `
  -AzureDevOpsProject <project> `
  -AzureDevOpsRepo <repo> `
  -EnableWindows `
  -EnsureWindowsDocker
```

### Parameter Reference

| Parameter | Required | Description | Example |
|-----------|----------|-------------|---------|
| `-InstanceNumber` | Yes | Unique identifier for this deployment | `002` |
| `-Location` | Yes | Azure region for resources | `canadacentral` |
| `-ADOCollectionName` | Yes | Azure DevOps organization name | `MngEnvMCAP675646` |
| `-AzureDevOpsProject` | Yes | Azure DevOps project name | `AKS_agents_002` |
| `-AzureDevOpsRepo` | Yes | Repository name in Azure DevOps | `ADO_az-devops-agents-k8s` |
| `-EnableWindows` | No | Enable Windows agent builds | (switch) |
| `-EnsureWindowsDocker` | No | Install Docker on Windows nodes | (switch) |
| `-BuildInPipeline` | No | Skip local builds, use pipeline | (switch) |
| `-ContainerRegistryName` | No | Use existing ACR (skip creation) | `myacr` |

### Example Command

```powershell
# Automated Windows DinD setup - works on both Azure AKS and AKS-HCI
.\bootstrap-and-build.ps1 `
  -InstanceNumber 002 `
  -Location canadacentral `
  -ADOCollectionName MngEnvMCAP675646 `
  -AzureDevOpsProject AKS_agents_002 `
  -AzureDevOpsRepo ADO_az-devops-agents-k8s `
  -EnableWindows `
  -EnsureWindowsDocker
```

> **Screenshot:** Bootstrap script executing in PowerShell

<img alt="PowerShell window showing bootstrap-and-build.ps1 command executing with parameters" src="https://github.com/user-attachments/assets/cf66450f-4a39-4d75-a2ec-9203f97be870" />

---

## Step 5: Monitor Script Execution

The bootstrap script provides detailed progress output. Monitor each phase to ensure successful completion.

### Initial Script Output

> **Screenshot:** Bootstrap script starting with initial configuration output

<img alt="PowerShell showing bootstrap script initial output with configuration summary" src="https://github.com/user-attachments/assets/47b8f996-813b-452c-8f9c-7671c4f50133" />

### Phase 1: Azure Infrastructure Deployment

The script first creates the AKS cluster and Azure Container Registry:

> **Screenshot:** Azure portal showing AKS cluster and ACR being provisioned

<img alt="Azure portal resource group showing AKS cluster and Container Registry resources" src="https://github.com/user-attachments/assets/752f07e0-006b-4599-9264-6b2e2048ec98" />

### Phase 2: Build and Push Agent Images

The script builds Linux images first, then Windows images:

> **Screenshot:** Docker build progress for Linux and Windows agent images

<img alt="Terminal showing Docker build and push progress for agent images" src="https://github.com/user-attachments/assets/ba7e6482-d7d3-42f1-8564-b43fe4c50690" />

> **Screenshot:** Images pushed to Azure Container Registry

<img alt="Azure portal showing container images in ACR repository list" src="https://github.com/user-attachments/assets/51f2b649-e70f-4247-95ae-dedec667e77e" />

> **Screenshot:** Image tags in the container registry showing version information

<img alt="ACR repository showing image tags with version and date information" src="https://github.com/user-attachments/assets/104c39bf-fd9f-43bf-8b3e-0a24914efa50" />

### Phase 3: Agent Deployment Progress

The script continues deploying agents to the Kubernetes cluster:

> **Screenshots:** Deployment progress showing pods being created

<img alt="Terminal output showing Helm deployment progress" src="https://github.com/user-attachments/assets/cd567c1a-8df9-4686-a1ea-3c10f8e96fd8" />

<img alt="Kubernetes dashboard showing agent pods starting" src="https://github.com/user-attachments/assets/68bd9b05-378f-4ac2-95a2-aa62df1bef69" />

<img alt="kubectl output showing pod status" src="https://github.com/user-attachments/assets/d446f8b7-7e13-454f-96d5-34667f30bb54" />

<img alt="Agent registration progress in terminal" src="https://github.com/user-attachments/assets/69e9ba86-5c27-45a9-bcd2-d1d315c07058" />

<img alt="Successful agent registration confirmation" src="https://github.com/user-attachments/assets/94f72a77-9dfa-49a1-85fb-a435907a1113" />

### Windows Docker-in-Docker (DinD) Setup

If you enabled `-EnableWindows -EnsureWindowsDocker`, the script automatically installs Docker on Windows nodes:

> **Screenshot:** Windows DinD installation and configuration

<img alt="Terminal showing Windows Docker installation on AKS nodes" src="https://github.com/user-attachments/assets/c79edeb1-0f45-4425-9c00-eab0fd379b54" />

---

## Step 6: Complete Azure DevOps Setup

After the bootstrap script completes, review the artifacts created in Azure DevOps.

### Created Azure DevOps Artifacts

The bootstrap script creates several resources in your Azure DevOps project:

> **Screenshot:** Azure DevOps project overview showing created resources

<img alt="Azure DevOps project dashboard with pipelines and repos" src="https://github.com/user-attachments/assets/fa465946-efb2-49cb-b42b-848bfee5bd97" />

<img alt="Azure DevOps repository with imported code" src="https://github.com/user-attachments/assets/183e0f57-8d86-44b3-9cb3-845f40131834" />

#### Pipelines Created

The following pipelines are automatically created:

| Pipeline | Purpose |
|----------|---------|
| `deploy-selfhosted-agents-helm` | Helm deployment of agent pools |
| `validate-selfhosted-agents` | Verify agent registration |
| `weekly-agent-images-refresh` | Scheduled image rebuilds |
| `uninstall-selfhosted-agents` | Cleanup pipeline |

> **Screenshot:** Pipelines list in Azure DevOps

<img alt="Azure DevOps Pipelines section showing all created pipelines" src="https://github.com/user-attachments/assets/84e19177-4d24-4caa-a8b3-130f78e131ec" />

#### Library (Variable Groups and Secure Files)

The script creates a variable group with connection secrets and uploads the kubeconfig as a secure file:

> **Screenshot:** Library section showing variable groups and secure files

<img alt="Azure DevOps Library with variable group containing deployment secrets" src="https://github.com/user-attachments/assets/fd1e9a2c-3942-4ddd-ba28-01b6a4d7dd7a" />

### Commit and Push Pipeline Changes

If the bootstrap modified pipeline YAML files, commit and push the changes:

> **Screenshot:** Git changes ready to commit in VS Code

<img alt="VS Code source control showing modified files ready to commit" src="https://github.com/user-attachments/assets/11405954-5fc9-4880-bf85-2ea7af28e21a" />

### Create Service Connection (If Needed)

If you didn't use the `-CreateWifServiceConnection` switch, manually create an Azure Resource Manager service connection:

> **Screenshot:** Service connection setup in Azure DevOps

<img alt="Azure DevOps service connections page with ARM connection configuration" src="https://github.com/user-attachments/assets/baba4d5a-3528-4f83-ad6e-c330f1eddb44" />

---

## Step 7: Run Build Docker Images Pipeline

If you used the `-BuildInPipeline` switch during bootstrap, run the Docker image build pipeline now.

1. Navigate to **Pipelines** and locate the weekly agent images refresh pipeline
2. Click **Run pipeline** to start the build

> **Screenshot:** Weekly agent images refresh pipeline ready to run

<img alt="Azure DevOps Pipelines page showing weekly-agent-images-refresh pipeline with Run pipeline button" src="https://github.com/user-attachments/assets/bdb7a425-c056-43fa-9859-95753cd2fbf8" />

3. Accept the pipeline permissions when prompted

> **Screenshot:** Pipeline permissions approval dialog

<img alt="Azure DevOps pipeline permissions dialog requesting access to resources" src="https://github.com/user-attachments/assets/6633fb66-5d04-4c8e-a3a9-9b03a19b5c45" />

4. Monitor the build progress (typically takes approximately 50 minutes)

> **Screenshot:** Pipeline execution showing build stages in progress

<img alt="Azure DevOps pipeline run showing Docker image build stages completing" src="https://github.com/user-attachments/assets/78bf6ed7-a5bd-415a-8255-45d9bc5ebbee" />

### Add Generic Contribute Permissions

If you encounter a permissions error during the build:

> **Screenshot:** Pipeline error indicating missing permissions

<img alt="Azure DevOps pipeline error message showing insufficient permissions for repository operations" src="https://github.com/user-attachments/assets/6d418259-25d6-43b0-82cc-dbc43eb04e1f" />

Grant Contribute permissions to the build service:

> **Screenshot:** Repository security settings showing permission configuration

<img alt="Azure DevOps repository security settings with Contribute permission being granted to build service" src="https://github.com/user-attachments/assets/a388176b-4b59-4582-bd73-21f96698e025" />

After granting permissions, rerun the pipeline.

---

## Step 8: Deploy Agents with Helm Pipeline

Run the Helm deployment pipeline to deploy agents to your Kubernetes cluster.

### Run the Deploy Pipeline

1. Navigate to **Pipelines** → **deploy-selfhosted-agents-helm**
2. Click **Run pipeline**
3. Configure the parameters as needed

> **Screenshot:** Pipeline run configuration dialog

<img alt="Azure DevOps run pipeline dialog with deployment parameters" src="https://github.com/user-attachments/assets/f357889a-b7ce-4f38-80be-33ae67f2f8ac" />

<img alt="Pipeline parameters showing OS selection and replica counts" src="https://github.com/user-attachments/assets/5191bdc3-42e3-457d-a212-3a56d39d415f" />

### Monitor Pipeline Execution

Watch the pipeline execution to ensure successful deployment:

> **Screenshot:** Pipeline execution in progress

<img alt="Azure DevOps pipeline run showing stages completing" src="https://github.com/user-attachments/assets/cc2283cb-7486-43f9-a171-a130b5656ee8" />

> **Screenshot:** Key deployment step showing Helm install

<img alt="Pipeline task log showing Helm upgrade/install command output" src="https://github.com/user-attachments/assets/23b4fa32-6b03-4bcc-9dfc-0cef6d295e11" />

### Verify Agent Pools

After successful deployment, check the agent pools in Azure DevOps:

1. Go to **Organization Settings** → **Agent pools**
2. Find your newly created pools (e.g., `linux-agents-002`, `windows-agents-002`)

> **Screenshot:** Agent pools showing registered agents

<img alt="Azure DevOps Agent pools page showing Linux and Windows pools with online agents" src="https://github.com/user-attachments/assets/8948d6ef-b6fe-44f9-b9d1-0d9815a1057b" />

### Triggered Validation Pipelines

The deployment may trigger validation pipelines automatically:

> **Screenshot:** Triggered pipelines list

<img alt="Azure DevOps Pipelines showing triggered validation runs" src="https://github.com/user-attachments/assets/59455313-6e16-4bcd-8486-e8524db1110b" />

---

## Step 9: Verify Working System

Confirm your self-hosted agents are fully operational.

### Successful Deployment Overview

A fully working system includes:

- ✅ Agent pools created in Azure DevOps
- ✅ Agents registered and online
- ✅ Pipelines able to queue jobs on self-hosted pools
- ✅ KEDA autoscaling configured (optional)

> **Screenshot:** Fully operational agent system

<img alt="Azure DevOps dashboard showing healthy agent pools and successful pipeline runs" src="https://github.com/user-attachments/assets/0ae39bc4-71ec-45f2-a9b3-ceb19f28dba6" />

<img alt="Kubernetes dashboard showing running agent pods" src="https://github.com/user-attachments/assets/acbff963-63e5-4a67-aa9a-c8353c530b8b" />

### Increase Parallel Jobs (If Needed)

If you see pipelines queuing, you may need to increase parallel job limits:

1. Go to **Organization Settings** → **Parallel jobs**
2. Increase the limit for self-hosted agents

> **Screenshot:** Parallel jobs configuration

<img alt="Azure DevOps Organization settings showing parallel jobs configuration" src="https://github.com/user-attachments/assets/46a46588-4cf5-478e-81e5-4989ca4c86e8" />

<img alt="Parallel jobs limit increased to allow more concurrent builds" src="https://github.com/user-attachments/assets/6e28f1a7-42e4-4de3-aca8-2370b4557580" />

### Agent Pool Capacity

With proper configuration, you can run multiple agents:

> **Screenshot:** Multiple agents in pool

<img alt="Agent pool showing multiple agents registered and ready" src="https://github.com/user-attachments/assets/644af647-2bd8-46b5-b21c-930cdffd16be" />

> **Screenshot:** Full deployment with 5 Windows and 5 Linux agents

<img alt="Azure DevOps showing 10 total agents - 5 Windows and 5 Linux" src="https://github.com/user-attachments/assets/71d30a01-2292-4c34-9f85-8797bd5aecb7" />

### Key Pipelines

Your project should have these 4 key pipelines operational:

> **Screenshot:** Key pipelines list

<img alt="Azure DevOps Pipelines list showing the 4 main pipelines" src="https://github.com/user-attachments/assets/3b622165-ca9b-4df3-a886-4e57ad5953c5" />

<img alt="Pipeline details showing recent runs and status" src="https://github.com/user-attachments/assets/d0c934ef-617f-485c-b1d9-fd53d17d5acf" />

---

## Autoscaling

The solution supports two layers of autoscaling for cost efficiency:

### KEDA (Pod-Level Scaling)

KEDA watches Azure DevOps queue depth and scales agent pods automatically:

| Setting | Default | Description |
|---------|---------|-------------|
| `minReplicas` | 1 | Minimum agent pods maintained |
| `maxReplicas` | 20 | Maximum agent pods KEDA will scale to |

### AKS Cluster Autoscaler (Node-Level Scaling)

When pods need more capacity, the cluster autoscaler adds VM nodes:

| Platform | Node Scale-Up Time | Pod Startup Time |
|----------|-------------------|------------------|
| Linux | 2-3 minutes | 10-30 seconds |
| Windows | 3-5 minutes | 60-120 seconds |

> **Screenshot:** Autoscaler in action scaling nodes

<img alt="Azure portal showing AKS cluster autoscaler scaling up nodes" src="https://github.com/user-attachments/assets/f34dd675-4e96-44c1-bec0-e68340178453" />

The autoscaler can scale nodes up or down based on demand.

> **Screenshot:** Node pool scaling configuration in Azure portal

<img alt="Azure portal AKS node pool settings showing scale up and scale down configuration options" src="https://github.com/user-attachments/assets/e46606de-7d2f-4af2-9354-5dc1196da86e" />


### Monitoring Self-Hosted Agents in Azure Portal

When using **self-hosted agents** on Azure Kubernetes Service (AKS), monitoring resource utilization helps optimize performance and cost.

#### Pod Scaling Behavior

When deploying Azure DevOps self-hosted agents as Windows containers on AKS:

- Each Windows pod runs a single agent instance
- KEDA scales pods horizontally based on Azure DevOps queue depth
- The cluster autoscaler adds nodes when pod capacity is exceeded
- **Resource consideration**: Windows containers have higher resource requirements than Linux containers
- For the given SKU configuration, approximately **3 agent pods** fit per Windows node due to memory and CPU constraints

> **Tip:** Monitor the Azure Portal to understand scaling patterns and right-size your agent infrastructure based on actual workload demands.

> **Screenshot:** Azure Portal monitoring view for container instances showing scaling behavior when pipeline jobs are queued

<img alt="Azure Portal showing container instance monitoring with three Windows containers per node, demonstrating horizontal scaling behavior for self-hosted agents" src="https://github.com/user-attachments/assets/a6961c02-e57c-4239-959d-058f6c211920" />

#### Key Metrics to Monitor

| Metric | Why It Matters |
|--------|----------------|
| **CPU Utilization** | High CPU may indicate need for larger SKU or more pods |
| **Memory Usage** | Windows containers require more memory; monitor for OOM issues |
| **Pod Count** | Track scaling to correlate with Azure DevOps queue depth |
| **Pod Restarts** | Frequent restarts may indicate configuration or health issues |
| **Network I/O** | High network usage during artifact upload/download phases |



---

## Windows Docker Installer Daemon Set

The solution includes a DaemonSet that automatically installs Docker on new Windows nodes, ensuring Docker-in-Docker capabilities are available without manual intervention.

> **Screenshot:** Windows Docker installer DaemonSet configuration in Kubernetes

<img alt="Kubernetes DaemonSet YAML configuration showing Windows Docker installer with node selector and volume mounts" src="https://github.com/user-attachments/assets/7be9740a-e46d-4546-82ff-d1b4db729343" />

---

## Troubleshooting

### Common Issues and Solutions

| Symptom | Possible Cause | Solution |
|---------|---------------|----------|
| Pod CrashLoopBackOff | Wrong PAT/URL/pool | Check logs, regenerate PAT, verify base64 encoding |
| Agent stays offline | Network egress blocked | Ensure outbound HTTPS to dev.azure.com is allowed |
| KEDA not scaling | Missing TriggerAuthentication | Validate CRDs, run `kubectl describe scaledobject` |
| Windows deploy pending | No Windows nodes | Add Windows nodepool with proper tolerations |
| DinD build fails | RuntimeClass not found | Install Sysbox runtime |

### Debugging Steps

> **Screenshot:** Troubleshooting with kubectl commands

<img alt="Terminal showing kubectl logs and describe commands for debugging" src="https://github.com/user-attachments/assets/f5ea0784-a89d-479b-982e-7569fe1d0a65" />

<img alt="Pod logs showing agent registration error messages" src="https://github.com/user-attachments/assets/bf9059c7-6be9-4063-8132-389105d0fe31" />

### Rerun Idempotent Pipeline

The deploy pipeline is idempotent and safe to rerun:

> **Screenshot:** Rerunning the deployment pipeline

<img alt="Azure DevOps pipeline rerun dialog" src="https://github.com/user-attachments/assets/f0e5db36-528b-431d-8665-5a631712fa7e" />

<img alt="Pipeline run completing successfully after retry" src="https://github.com/user-attachments/assets/6c8ecfdf-a559-4c50-80c7-b25589b8f05e" />

### Repository Tagging Permissions

To tag the repository, ensure the build service has **Contribute** permission:

> **Screenshot:** Repository permissions for tagging

<img alt="Azure DevOps repository security settings showing Contribute permission" src="https://github.com/user-attachments/assets/043031ba-4153-436e-b99e-1cc47920bb6e" />

### Missing DinD Variant Images

Ensure DinD images exist in the container registry:

> **Screenshot:** ACR showing DinD variant images

<img alt="Azure Container Registry repositories showing dind image variants" src="https://github.com/user-attachments/assets/c38aa531-0a88-4e83-b046-03f45c6cb1c7" />

### Windows DinD Pipe Issue

If you see this error:

```text
Docker engine pipe '\\.\pipe\docker_engine' not found.
This Windows DinD agent should have the host Docker pipe mounted.
```

**Solution:** Rerun the "deploy self hosted" pipeline to ensure Docker is properly installed and the pipe is mounted:

> **Screenshot:** Redeploying to fix Windows DinD

<img alt="Pipeline run to redeploy Windows agents with Docker support" src="https://github.com/user-attachments/assets/4123c848-d1d0-45cd-9d9c-89150dd6953f" />

After redeployment, validate the agents:

> **Screenshot:** Successful validation after fix

<img alt="Validation pipeline showing successful Docker DinD test" src="https://github.com/user-attachments/assets/ff6d4976-d023-487b-a3f6-38b6d6da099f" />

### Performance Tuning: Wait Times

Configure wait times for agent startup in validation pipelines:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `linuxHelloWaitSeconds` | 120 | Wait time for Linux agent startup |
| `windowsHelloWaitSeconds` | 180 | Wait time for Windows agent startup |

> **Screenshot:** Linux agent wait time configuration

<img alt="Pipeline parameter showing Linux wait time setting" src="https://github.com/user-attachments/assets/ab2b081d-679c-4430-82d3-259eab63ce69" />

> **Screenshot:** Windows agent wait time configuration

<img alt="Pipeline parameter showing Windows wait time setting" src="https://github.com/user-attachments/assets/48f53892-7fbf-49e9-a3f7-f1cff0736cfd" />

---

## Additional Resources

- **Repository:** [github.com/cad4devops/ADO_az-devops-agents-k8s](https://github.com/cad4devops/ADO_az-devops-agents-k8s)
- **Documentation:** See the `docs/` folder in the repository for detailed guides
- **Issues:** [GitHub Issue Tracker](https://github.com/cad4devops/ADO_az-devops-agents-k8s/issues)

### Maintainers

| Name | Profile |
|------|---------|
| Emmanuel Knafo | [LinkedIn](https://www.linkedin.com/in/emmanuelknafo/) |
| AJ Enns | [LinkedIn](https://www.linkedin.com/in/ajenns/) |

---

*Last updated: February 2026*





