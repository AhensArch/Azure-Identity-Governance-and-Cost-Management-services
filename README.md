# Azure Identity, Governance, and Cost Management Labs

A collection of hands-on Microsoft Azure labs for practicing identity, access control, governance guardrails, managed identities, tagging, and cost filtering. The labs primarily use the Azure Portal and include Azure CLI alternatives where applicable.

> **Cost:** The labs are designed to incur no charges. Some exercises inspect or validate resources that are not created; always remove the resources and assignments described in each cleanup section.

## Lab Overview

| Lab | Topic | What you will practice |
|---|---|---|
| [Lab 1: Role-Based Access Control (RBAC) & Custom Roles](Lab%201%3A%20Role-Based%20Access%20Control%20%28RBAC%29%20%26%20Custom%20Roles.md) | Identity and access | Assign Reader access, create a least-privilege custom role, and verify effective permissions |
| [Lab 2: Azure Policy Guardrails & Resource Locks](Lab%202%20%E2%80%94%20Azure%20Policy%20Guardrails%20%26%20Resource%20Locks%20%28%240.00%29.md) | Governance | Restrict allowed locations, test policy validation, and use a delete lock |
| [Lab 3: User-Assigned Managed Identity](Lab%203%3A%20User-Assigned%20Managed%20Identity%20%28Zero-Password%20Authentication%29.md) | Passwordless authentication | Create a managed identity, inspect its Entra ID IDs, and assign scoped RBAC access |
| [Lab 4: FinOps Tagging & Cost Management Filtering](Lab%204%3A%20FinOps%20Tagging%20%26%20Cost%20Management%20Filtering.md) | Cost governance | Apply FinOps tags, inherit tags with Azure Policy, and filter cost analysis |

## Prerequisites

- An Azure subscription with permission to create resource groups and perform the lab operations.
- Permission to use Microsoft Entra ID, Azure RBAC, Azure Policy, and Resource Locks.
- Access to the Azure Portal.
- Azure CLI with `az login` completed for the optional CLI exercises.
- A browser with access to `https://portal.azure.com`.

Before starting, note the subscription you intend to use. Several labs refer to the example subscription name `2026-ahens-test`; replace it with your own subscription name or ID where needed.

## Recommended Preparation

1. Sign in to the Azure Portal.
2. If using Azure CLI, sign in and verify the active subscription:

   ```bash
   az login
   az account show --output table
   ```

3. Set the intended subscription if it is not already active:

   ```bash
   az account set --subscription "<your-subscription-name-or-id>"
   ```

4. Confirm that you can create resource groups and assign roles in the selected subscription.

## Labs

### Lab 1: RBAC and Custom Roles

Create `rg-rbac-lab`, add a test Entra user, assign the built-in Reader role, and create a custom `VM-Restarter` role with only start, restart, and read actions.

Key learning outcomes:

- Understand resource-group scope.
- Practice least-privilege access.
- Verify effective permissions in Access control (IAM).

[Open Lab 1](Lab%201%3A%20Role-Based%20Access%20Control%20%28RBAC%29%20%26%20Custom%20Roles.md)

### Lab 2: Azure Policy and Resource Locks

Create `rg-policy-lab`, assign the Allowed locations policy to permit only UAE North, and deliberately attempt an out-of-region storage account deployment to observe a validation-time block.

You will also add a Delete lock and verify that Azure prevents resource group deletion until the lock is removed.

Key learning outcomes:

- Understand Azure Policy assignment and evaluation.
- Prevent non-compliant deployments before resources are created.
- Protect resources from accidental deletion.

[Open Lab 2](Lab%202%20%E2%80%94%20Azure%20Policy%20Guardrails%20%26%20Resource%20Locks%20%28%240.00%29.md)

### Lab 3: User-Assigned Managed Identity

Create `rg-identity-lab` and `id-app-backend`, inspect the managed identity's client and principal IDs, and grant it Reader access to the resource group.

Key learning outcomes:

- Understand passwordless Azure service authentication.
- Distinguish a managed identity's client ID from its principal ID.
- Assign an identity permissions at resource-group scope.

[Open Lab 3](Lab%203%3A%20User-Assigned%20Managed%20Identity%20%28Zero-Password%20Authentication%29.md)

### Lab 4: FinOps Tagging and Cost Analysis

Create development and production resource groups, apply FinOps tags, assign a tag-inheritance policy, and practice filtering and grouping in Cost analysis.

Key learning outcomes:

- Attribute costs with resource-group tags.
- Use Azure Policy for tag governance.
- Filter and group usage records in Cost Management.

[Open Lab 4](Lab%204%3A%20FinOps%20Tagging%20%26%20Cost%20Management%20Filtering.md)

## Resources Created

Depending on the labs you complete, you may create:

| Resource | Name |
|---|---|
| Resource groups | `rg-rbac-lab`, `rg-policy-lab`, `rg-identity-lab`, `rg-finops-dev`, `rg-finops-prod` |
| Entra test user | `lab-junior-ops@<your-domain>.onmicrosoft.com` |
| Custom role | `VM-Restarter` |
| Policy assignment | Allowed locations |
| Resource lock | `BlockDelete` |
| User-assigned managed identity | `id-app-backend` |
| Policy assignments | Tag inheritance |

## Cleanup

Complete each lab's cleanup section after the exercises.

The Azure CLI can remove some resource groups quickly:

```bash
az group delete --name rg-rbac-lab --yes --no-wait
az group delete --name rg-policy-lab --yes --no-wait
az group delete --name rg-identity-lab --yes --no-wait
az group delete --name rg-finops-dev --yes --no-wait
az group delete --name rg-finops-prod --yes --no-wait
```

Before deleting `rg-policy-lab`, remove the `BlockDelete` lock. Remove the Lab 1 test user and Lab 2/Lab 4 policy assignments in the Azure Portal as described in their labs.
