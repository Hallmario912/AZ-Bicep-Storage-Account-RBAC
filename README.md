# Azure Blob Storage Access Troubleshooting with Bicep

## Goal

Deploy a private Azure Blob Storage container, reproduce a Microsoft Entra data-access error, and resolve it with a role scoped to that container.

## Setup

[main.bicep](main.bicep) defines a Standard LRS storage account, its default Blob service, and a container named `reports`. The template disables anonymous blob access and Shared Key authentication and requires HTTPS. The lab used a dedicated resource group in East US.

From the folder containing `main.bicep`, run these commands in PowerShell with Azure CLI signed in to your lab subscription.

```powershell
az bicep build --file .\main.bicep --stdout | Out-Null
$LASTEXITCODE
az group create --name rg-az104-bicep-storage-rbac --location eastus --output table
az deployment group what-if --resource-group rg-az104-bicep-storage-rbac --template-file .\main.bicep
az deployment group create --name storage-rbac-lab --resource-group rg-az104-bicep-storage-rbac --template-file .\main.bicep --query properties.provisioningState --output tsv
```

The first What-If run showed no changes, and the saved file being read had no resource declarations. After saving the full storage template and pointing the command at that file, What-If showed three resources to create. The deployment returned `Succeeded`, and `reports` appeared in the Azure portal.

## Test

1. **Before.** I opened `reports` in the Azure portal using my Microsoft Entra account. I could see the container, but Azure denied the request to list its files.

   ![Azure portal denied the Entra request to list files in reports](Screenshot%202026-12-01%20140501.png)

2. **Fix.** In **reports → Access control (IAM)**, I assigned my lab account **Storage Blob Data Contributor** at the container scope.
3. **After.** I uploaded `sample-report.txt` through the portal, verifying that my account had write access to the private container.

The project screenshots capture the What-If summary, the private container configuration, and the initial access-denied message. A separate read-only download and upload-denial test remains unverified.

**Role assignment evidence.** I assigned the James Carter test account the **Reader** role at the storage account scope.

![James Carter test account assigned Reader at the storage account scope](Screenshot%202026-12-01%20143239.png)

## Cleanup

Cleanup was pending when I recorded the lab results. To remove the lab resources and their scoped role assignments, delete the dedicated resource group and check that it no longer exists.

```powershell
az group delete --name rg-az104-bicep-storage-rbac
az group exists --name rg-az104-bicep-storage-rbac
```

An existence check of `false` confirms the resource group is gone.
