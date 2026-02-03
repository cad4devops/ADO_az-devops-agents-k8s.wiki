# Quick Start

## Import Repository to your Azure DevOps Organization

1. use url ```https://github.com/cad4devops/ADO_az-devops-agents-k8s.git```
<img alt="image" src="https://github.com/user-attachments/assets/00ba127d-b6c6-405f-ab03-89646b895e0a" />

## If running locally, ensure Docker is running

<img alt="image" src="https://github.com/user-attachments/assets/5a395e6e-0bae-4382-9b36-9ea3899336a5" />

Good idea to pre-pull windows images

```PowerShell
docker pull mcr.microsoft.com/windows/servercore:ltsc2025
docker pull mcr.microsoft.com/windows/servercore:ltsc2022
docker pull mcr.microsoft.com/windows/servercore:ltsc2019
```

<img alt="image" src="https://github.com/user-attachments/assets/428a353b-1b2a-4f44-ad3b-69feb22cc4ef" />


## Otherwise use BuildInPipeline switch

<img alt="image" src="https://github.com/user-attachments/assets/f69263b3-bca1-4841-abf6-358b805cb822" />

And run the weekly pipeline to build the docker images:
<img alt="image" src="https://github.com/user-attachments/assets/1562cf88-9f3e-4c9c-8c2f-ab058c6e162c" />
This will also generate the wiki of image contents (**Tooling Report**):
<img alt="image" src="https://github.com/user-attachments/assets/4a0a5fee-abec-4124-8286-758de6548d3d" />


## Set: Environment variable AZDO_PAT set with Azure DevOps Personal Access Token

The AZDO_PAT (Azure DevOps Personal Access Token) requires the following scopes:

* **Agent Pools**: read, manage
* **Build**: read, execute
* **Code**: read
* **Variable Groups**: read, create, manage
* **Secure Files**: read, create, manage

These scopes are needed because the bootstrap script uses the PAT to:

- Query and create agent pools
- Create/update variable groups with secrets
- Upload secure files (like kubeconfig)
- Trigger pipeline runs
- Access repository information

The script validates the PAT and will list these required scopes if it detects a placeholder value.

## Run bootstrap script

1. clone locally
<img alt="image" src="https://github.com/user-attachments/assets/d4eeb2b2-951e-44d7-9145-240582598910" />
<img alt="image" src="https://github.com/user-attachments/assets/7efc0f99-c3e7-4dca-916b-e334a9819249" />
1. run bootstrap script

```PowerShell
# Automated Windows DinD setup - works on both Azure AKS and AKS-HCI
.\bootstrap-and-build.ps1 `
  -InstanceNumber 002 `
  -Location canadacentral `
  -ADOCollectionName <org> `
  -AzureDevOpsProject <project> `
  -AzureDevOpsRepo <repo> `
  -EnableWindows `
  -EnsureWindowsDocker
```

For instance:

```PowerShell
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
<img alt="image" src="https://github.com/user-attachments/assets/cf66450f-4a39-4d75-a2ec-9203f97be870" />

## Follow script execution

1. Example output
<img alt="image" src="https://github.com/user-attachments/assets/47b8f996-813b-452c-8f9c-7671c4f50133" />

### AKS and Container Registry

1. get created first
<img alt="image" src="https://github.com/user-attachments/assets/752f07e0-006b-4599-9264-6b2e2048ec98" />

### Linux then Windows Agent Images will be built and pushed

<img alt="image" src="https://github.com/user-attachments/assets/ba7e6482-d7d3-42f1-8564-b43fe4c50690" />

<img alt="image" src="https://github.com/user-attachments/assets/51f2b649-e70f-4247-95ae-dedec667e77e" />

with tags:
<img alt="image" src="https://github.com/user-attachments/assets/104c39bf-fd9f-43bf-8b3e-0a24914efa50" />


<img alt="image" src="https://github.com/user-attachments/assets/cd567c1a-8df9-4686-a1ea-3c10f8e96fd8" />

<img alt="image" src="https://github.com/user-attachments/assets/68bd9b05-378f-4ac2-95a2-aa62df1bef69" />

<img alt="image" src="https://github.com/user-attachments/assets/d446f8b7-7e13-454f-96d5-34667f30bb54" />

<img alt="image" src="https://github.com/user-attachments/assets/69e9ba86-5c27-45a9-bcd2-d1d315c07058" />

<img alt="image" src="https://github.com/user-attachments/assets/94f72a77-9dfa-49a1-85fb-a435907a1113" />


### Windows DIND

<img alt="image" src="https://github.com/user-attachments/assets/c79edeb1-0f45-4425-9c00-eab0fd379b54" />

### Azure DevOps Artifacts created

<img alt="image" src="https://github.com/user-attachments/assets/fa465946-efb2-49cb-b42b-848bfee5bd97" />

<img alt="image" src="https://github.com/user-attachments/assets/183e0f57-8d86-44b3-9cb3-845f40131834" />

1. pipelines
<img alt="image" src="https://github.com/user-attachments/assets/84e19177-4d24-4caa-a8b3-130f78e131ec" />
1. library
<img alt="image" src="https://github.com/user-attachments/assets/fd1e9a2c-3942-4ddd-ba28-01b6a4d7dd7a" />

## Next Steps

### Commit and Push Pipeline Changes

1. do push
<img alt="image" src="https://github.com/user-attachments/assets/11405954-5fc9-4880-bf85-2ea7af28e21a" />

### Create Service Connection if CreateWifServiceConnection switch was not used

<img alt="image" src="https://github.com/user-attachments/assets/baba4d5a-3528-4f83-ad6e-c330f1eddb44" />


### Run Helm Pipeline

1. as:
<img alt="image" src="https://github.com/user-attachments/assets/f357889a-b7ce-4f38-80be-33ae67f2f8ac" />
<img alt="image" src="https://github.com/user-attachments/assets/5191bdc3-42e3-457d-a212-3a56d39d415f" />

### Monitor pipeline Execution

1. ensure it works
<img alt="image" src="https://github.com/user-attachments/assets/cc2283cb-7486-43f9-a171-a130b5656ee8" />
1. key step
<img alt="image" src="https://github.com/user-attachments/assets/23b4fa32-6b03-4bcc-9dfc-0cef6d295e11" />
1. should now see the agent pools
<img alt="image" src="https://github.com/user-attachments/assets/8948d6ef-b6fe-44f9-b9d1-0d9815a1057b" />

### See the triggerered pipelines

1. as
<img alt="image" src="https://github.com/user-attachments/assets/59455313-6e16-4bcd-8486-e8524db1110b" />

### Fully working system

1. looks like
<img alt="image" src="https://github.com/user-attachments/assets/0ae39bc4-71ec-45f2-a9b3-ceb19f28dba6" />
<img alt="image" src="https://github.com/user-attachments/assets/acbff963-63e5-4a67-aa9a-c8353c530b8b" />

### If not enough parallel jobs

1. increase it!
<img alt="image" src="https://github.com/user-attachments/assets/46a46588-4cf5-478e-81e5-4989ca4c86e8" />
1. to
<img alt="image" src="https://github.com/user-attachments/assets/6e28f1a7-42e4-4de3-aca8-2370b4557580" />
1. so should have many agents
<img alt="image" src="https://github.com/user-attachments/assets/644af647-2bd8-46b5-b21c-930cdffd16be" />
1. all 10 agents - 5 windows - 5 linux
<img alt="image" src="https://github.com/user-attachments/assets/71d30a01-2292-4c34-9f85-8797bd5aecb7" />
1. 4 key pipelines
<img alt="image" src="https://github.com/user-attachments/assets/3b622165-ca9b-4df3-a886-4e57ad5953c5" />
<img alt="image" src="https://github.com/user-attachments/assets/d0c934ef-617f-485c-b1d9-fd53d17d5acf" />


# Autoscaler

will autoscale nodes if needed:

<img alt="image" src="https://github.com/user-attachments/assets/f34dd675-4e96-44c1-bec0-e68340178453" />


# Troubleshooting

<img alt="image" src="https://github.com/user-attachments/assets/f5ea0784-a89d-479b-982e-7569fe1d0a65" />
<img alt="image" src="https://github.com/user-attachments/assets/bf9059c7-6be9-4063-8132-389105d0fe31" />


## Rerun the idempotent pipeline

<img alt="image" src="https://github.com/user-attachments/assets/f0e5db36-528b-431d-8665-5a631712fa7e" />

<img alt="image" src="https://github.com/user-attachments/assets/6c8ecfdf-a559-4c50-80c7-b25589b8f05e" />

In order to tag repo, need Contribute permission:

<img alt="image" src="https://github.com/user-attachments/assets/043031ba-4153-436e-b99e-1cc47920bb6e" />

## Need the DIND variant images in container registry

<img alt="image" src="https://github.com/user-attachments/assets/c38aa531-0a88-4e83-b046-03f45c6cb1c7" />

## Windows DIND Issue

```text
Starting: Docker DinD smoke test (Windows)
==============================================================================
Task         : PowerShell
Description  : Run a PowerShell script on Linux, macOS, or Windows
Version      : 2.266.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/powershell
==============================================================================
Generating script.
========================== Starting Command Output ===========================
"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Unrestricted -Command ". 'C:\azp\agent\_work\_temp\63b2f0a0-1f7f-4848-8d57-d8faf1f866a0.ps1'"
Windows DinD smoke test
Note: Requires Docker Engine installed on Windows nodes (works on both AKS and AKS-HCI with containerd)
Checking for Docker daemon access via named pipe: \\.\pipe\docker_engine
C:\azp\agent\_work\_temp\63b2f0a0-1f7f-4848-8d57-d8faf1f866a0.ps1 : Docker engine pipe '\\.\pipe\docker_engine' not 
found. This Windows DinD agent should have the host Docker pipe mounted.
At line:1 char:1
+ . 'C:\azp\agent\_work\_temp\63b2f0a0-1f7f-4848-8d57-d8faf1f866a0.ps1'
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (:) [Write-Error], WriteErrorException
    + FullyQualifiedErrorId : Microsoft.PowerShell.Commands.WriteErrorException,63b2f0a0-1f7f-4848-8d57-d8faf1f866a0.p 
   s1
##[error]PowerShell exited with code '1'.
 
Finishing: Docker DinD smoke test (Windows)
```

Rerun "deploy self hosted" pipeline

<img alt="image" src="https://github.com/user-attachments/assets/4123c848-d1d0-45cd-9d9c-89150dd6953f" />

And then revalidate

<img alt="image" src="https://github.com/user-attachments/assets/ff6d4976-d023-487b-a3f6-38b6d6da099f" />

with Linux wait times

<img alt="image" src="https://github.com/user-attachments/assets/ab2b081d-679c-4430-82d3-259eab63ce69" />

and windows wait times

<img alt="image" src="https://github.com/user-attachments/assets/48f53892-7fbf-49e9-a3f7-f1cff0736cfd" />





