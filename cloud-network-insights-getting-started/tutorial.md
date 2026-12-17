# Cloud Network Insights Getting Started Tutorial

## Before you begin

Set up and verify **Cloud Network Insights** in your Google Cloud project using **Antigravity CLI** and the **Cloud Network Insights** skill.

**Time to complete**: About 15 minutes

### Prerequisites

Before starting, ensure you have:
- A new test Google Cloud project with [billing enabled](https://cloud.google.com/billing/docs/how-to/modify-project#confirm_billing_is_enabled_on_a_project). Using a separate test project avoids interfering with an existing Cloud Network Insights setup (for production deployments, see the [dedicated-project best practice](https://cloud.google.com/network-intelligence-center/docs/cloud-network-insights/best-practices#gcp-projects)).
- The **Service Usage Admin** (`roles/serviceusage.serviceUsageAdmin`), **Cloud Network Insights Admin** (`roles/networkmanagement.CloudNetworkInsightsAdmin`), and **Monitoring Viewer** (`roles/monitoring.viewer`) IAM roles on the project, along with permissions to deploy your chosen Monitoring Point (such as **Compute Instance Admin (v1)**, `roles/compute.instanceAdmin.v1`, for a Compute Engine VM).
- Note that this tutorial provisions billable resources (Cloud Network Insights bills for active paths until disabled, and Monitoring Points on Compute Engine VMs or GKE are billed until you delete them), and first-time enablement requires accepting the Broadcom Terms of Service in the Google Cloud console.

## Run the Onboarding Assistant

Run the following command from the repository root (which **Open in Cloud Shell** sets up for you) to verify your environment, install the required skill, and launch Antigravity CLI interactively:

```bash
export PATH="$HOME/.local/bin:$PATH"; ./cloud-network-insights-getting-started/verify-env.sh && agy -i "Use the cloud-network-insights skill to onboard me to Cloud Network Insights: ask for my Google Cloud project ID, enable the service, deploy a Monitoring Point, create a starter Network or Web monitoring policy (prefixing new tutorial Monitoring Point, VM, and policy names with cni-tutorial-), verify the active paths, share the Google Cloud console link to view telemetry, and record the project ID, whether Cloud Network Insights was already enabled beforehand, and the created tutorial resource IDs (no secrets or tokens) in ~/cni-tutorial-state.json for cleanup."
```

**Tip**: On first launch, `agy` asks you to sign in, accept its terms, and trust this folder. During the session, `agy` may ask you to approve commands, and destructive steps such as cleanup also ask for your explicit approval. You can change command approval settings at any time by typing `/settings`.

During the interactive session, the Antigravity agent will:
1. Ask for your Google Cloud project ID and enable the APIs needed for your chosen setup.
2. Check your Cloud Network Insights provider status (or guide you to enable the `external` provider and accept the Broadcom Terms of Service if needed).
3. Help you deploy and verify a Monitoring Point on your chosen platform (such as a container on a new Compute Engine VM, an existing Linux host, a Compute Engine appliance VM, or a GKE cluster).
4. Create a starter Network or Web monitoring policy via the AppNeta API.
5. Verify that your monitored paths are active in Google Cloud and share a direct link to view telemetry in the Google Cloud console.

**Try more**: Before exiting `agy`, try asking: `Create a Cloud Network Insights alert policy for path outages` (ask the agent to add the alert policy ID to `~/cni-tutorial-state.json`, or remember to delete it during cleanup, as disabling Cloud Network Insights does not delete Cloud Monitoring alert policies).

## Clean up

<walkthrough-conclusion-trophy></walkthrough-conclusion-trophy>

You have onboarded to Cloud Network Insights and verified active synthetic monitoring paths!

If you created resources purely for testing and want to avoid ongoing charges (active paths and any Monitoring Point VMs/workloads continue billing until removed), clean up with the agent first so pre-existing Cloud Network Insights setups stay safe.

### Recommended: Clean up with Antigravity CLI

Ask in your active `agy` session, or run from the terminal (works across `agy` sessions using `~/cni-tutorial-state.json`):

```bash
export PATH="$HOME/.local/bin:$PATH"; agy -i "Use the cloud-network-insights skill to clean up only the resources created in this tutorial (read ~/cni-tutorial-state.json if present; keep pre-existing Cloud Network Insights enabled, ask before disabling if it was enabled for this tutorial, and delete ~/cni-tutorial-state.json when done)."
```

The agent reads `~/cni-tutorial-state.json` (or inventories the `cni-tutorial-` Monitoring Points, policies, hosts, and alert policies if the file is absent), asks for your explicit confirmation before deleting anything or turning Cloud Network Insights off, and removes `~/cni-tutorial-state.json` once cleanup finishes.

### Fallback: Manual cleanup

1. **Delete deployed Monitoring Point hosts**: Disabling Cloud Network Insights does not delete your Monitoring Point infrastructure. Remove only the hosts you created for this tutorial (see [Host Cleanup](https://github.com/google/skills/blob/main/skills/cloud/cloud-network-insights/references/monitoring-point-deployment.md#6-host-cleanup) for all platforms):
   - **Compute Engine VM** (container host or `gce-vm` appliance): `gcloud compute instances delete VM_NAME --zone=ZONE --project=PROJECT_ID`
   - **Terraform deployment**: `terraform destroy` in the Terraform bundle directory
   - **Container on a host you keep**: `./setup.sh uninstall` in the extracted bundle directory
   - **GKE / Kubernetes**: `helm list --namespace NAMESPACE`, then `helm uninstall RELEASE_NAME --namespace NAMESPACE`
2. **Delete any Cloud Monitoring alert policies you created**: If you created an alert policy during the session, delete it in Cloud Monitoring or with `gcloud monitoring policies delete POLICY_ID --project=PROJECT_ID`.
3. **Disable Cloud Network Insights (test projects only)**: Disabling Cloud Network Insights is [irreversible](https://cloud.google.com/network-intelligence-center/docs/cloud-network-insights/enable-network-insights#disable-cni) — it removes the project's AppNeta organization and every Monitoring Point record, policy, and path in the project, along with their history. Use this step **only** on a project where Cloud Network Insights was enabled just for this tutorial:

```bash
gcloud network-management network-monitoring-providers delete external \
  --location=global --project=PROJECT_ID --force
```

Alternatively, open [Cloud Network Insights Settings](https://console.cloud.google.com/net-intelligence/cloud-network-insights/settings) in the Google Cloud console, confirm the selected project at the top of the page, open the **Disable product** tab, type `disable`, and click **Confirm**.
