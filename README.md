# Extended Crane

This repository is an extension of [Crane](README_base_crane.md) (FinOps for Kubernetes). It adds carbon-aware recommenders that use Kepler energy metrics and the Electricity Maps API:

- CarbonIdleResource
- CarbonRightSizing
- CarbonHorizontalScaling
- CarbonTemporalShifting
- CarbonSpatialShifting

There are two ways to deploy the stack:

| | Option A: Azure (GitHub Actions) | Option B: local k3s (`deploy-stack.sh`) |
|---|---|---|
| Target | New AKS cluster created with Terraform | Existing local k3s cluster |
| Needs | Azure subscription, fork, GitHub secrets | `kubectl`, `helm`, a k3s cluster |
| Kepler power source | Estimator model | RAPL hardware counters |
| Used for | Cloud experiments | Workstation experiments |
| Described in | Sections 1 to 6 and 8 | Section 7 |

## 1. Fork the repository first 

**You must fork this repository before doing anything else: [ExtendedCrane](https://github.com/ekaterina-despotova/crane)**. The workflows run with your own GitHub Actions and read your own repository secrets. You cannot add secrets to, or run workflows in, a repository you do not own.

1. Click **Fork** at the top right of this repository on GitHub.
2. In your fork, open the **Actions** tab and click **I understand my workflows, go ahead and enable them**. GitHub disables workflows on new forks by default.
3. Do all the following steps in your fork.

## 2. What gets deployed

The workflow `.github/workflows/deploy-carbon-stack.yml` ("Deploy Carbon Optimization Stack") does the following, in order:

1. Creates an AKS cluster with Terraform (`terraform/deploy-kubernetes-cluster`). The resource group is `demoCarbonrg`, the cluster is `demo-carbon-aks`, the region is `swedencentral`, and the cluster has 3 `Standard_B2s_v2` nodes.
2. Deploys the demo application (AKS Store Demo, namespace `pets`), idle demo workloads and a Locust load generator (namespace `loadgen`).
3. Installs `kube-prometheus-stack` (namespace `monitoring`) and Kepler (namespace `kepler`) with Helm.
4. Installs the Crane CRDs, RBAC and `craned` with the carbon recommenders (namespace `crane-system`).
5. Applies the five carbon `RecommendationRule` examples from `examples/analytics/`.
6. Deploys the Crane dashboard and the carbon dashboard.
7. Prints the public URLs of the Crane Carbon Dashboard (`http://<ip>/carbon/`) and Locust (`http://<ip>:8089`) in the job log and the run summary.

The workflow `.github/workflows/cleanup-infra.yml` ("Cleanup infrastructure") destroys the cluster and the resource group.

## 3. Prerequisites

- An Azure subscription where you can create resources and a service principal.
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) installed locally, to create the service principal and the Terraform state storage.
- An [Electricity Maps](https://www.electricitymaps.com/) account and API key.
- A GitHub account with a fork of this repository.

### Create the Terraform state storage

Terraform stores its state in an Azure Storage account. The backend is configured in `terraform/deploy-kubernetes-cluster/providers.tf` and currently points to resources that belong to the repository author:

| Setting | Current value |
|---|---|
| Resource group | `terrytfStateRG` |
| Storage account | `terrytfstatestorageacc` |
| Container | `terrytfstatecontainer` |
| State key | `akstfstate.tfstate` |

You cannot use these values. Storage account names are globally unique, and these resources are in a different subscription. Create your own resource group, storage account and container in your subscription:

```bash
az group create --name <state-rg> --location swedencentral
az storage account create --name <unique-storage-account> --resource-group <state-rg> --sku Standard_LRS
az storage container create --name <container> --account-name <unique-storage-account> --auth-mode login
```

Then edit the `backend "azurerm"` block in `providers.tf` to use your names, and commit the change to your fork:

```hcl
backend "azurerm" {
  resource_group_name  = "<state-rg>"
  storage_account_name = "<unique-storage-account>"
  container_name       = "<container>"
  key                  = "akstfstate.tfstate"
}
```

### Create the service principal

```bash
az login
az ad sp create-for-rbac \
  --name "extended-crane-gh" \
  --role Contributor \
  --scopes /subscriptions/<SUBSCRIPTION_ID>
```

The command prints a JSON object. Use its values for the secrets below:

| JSON field | Secret |
|---|---|
| `appId` | `AZURE_CLIENT_ID` |
| `password` | `AZURE_CLIENT_SECRET` |
| `tenant` | `AZURE_TENANT_ID` |


Crane also uses this service principal inside the cluster (secret `az-vmss-credentials`) to scale down VMSS nodes, so `Contributor` on the subscription is required.

## 4. Add the GitHub secrets

In your fork, go to **Settings → Secrets and variables → Actions → New repository secret**. Create the following six secrets. The names are case-sensitive and must match exactly.

| Secret name | What to store |
|---|---|
| `AZURE_CLIENT_ID` | Application (client) ID of the service principal (`appId` from the command above). |
| `AZURE_CLIENT_SECRET` | Client secret of the service principal (`password` from the command above). |
| `AZURE_TENANT_ID` | Azure AD tenant ID (`tenant` from the command above). |
| `AZURE_SUBSCRIPTION_ID` | ID of the Azure subscription to deploy into. Find it with `az account show --query id -o tsv`. |
| `ELM_API_KEY` | Your Electricity Maps API key. It is stored in the cluster as the Kubernetes secret `electricity-maps-secret` (key `api-key`) and is used by the carbon recommenders. |
| `GH_PAT` | A GitHub personal access token, used to check out the public demo application manifests. See below. |

### About `GH_PAT`

The workflow checks out the demo application manifests from the public repository `ekaterina-despotova/aks-store-demo` (branch `feat/cloudDeployment`). You do not need to fork it. The workflow still reads the `GH_PAT` secret for this step, so create it:

1. Go to **GitHub → Settings → Developer settings → Personal access tokens** and create a token. Because the repository is public, the token needs no special permissions.
2. Store the token value as `GH_PAT`.

## 5. Optional configuration

- **Region:** the default is `swedencentral` (`terraform/deploy-kubernetes-cluster/variables.tf`).
- **Electricity zone:** the carbon recommenders use the Electricity Maps zone `SE` (`ELECTRICITY_MAPS_ZONE` in `deploy/crane/craned-deploy.yaml`). Change it to the zone that matches your region. The dashboard reads the same value.
- **Craned image:** the deployment uses the public image `ekaterinadespotova/crane-kepler:carbon-recommenders-v27` from Docker Hub (set in `deploy/crane/craned-deploy.yaml`). It can be pulled without credentials, so you do not need to build or change anything.

## 6. Deploy

1. In your fork, open the **Actions** tab.
2. Select **Deploy Carbon Optimization Stack**.
3. Click **Run workflow**, choose the main branch, and confirm.
4. Wait for the run to finish. This takes a while because the cluster, Prometheus and Kepler have to start.
5. Open the run summary or the last step ("Show access links"). It lists:
   - Crane Carbon Dashboard: `http://<ip>/carbon/`
   - Locust Load Generator: `http://<ip>:8089`

Start the load in Locust to generate traffic. After some time, the recommendation rules produce carbon-aware recommendations, which are visible in the dashboard. You can also check them with `kubectl get recommendations` after running `az aks get-credentials --resource-group demoCarbonrg --name demo-carbon-aks`.

## 7. Alternative: deploy on a local k3s cluster with `deploy-stack.sh`

The script `deploy-stack.sh` in the submission root (the folder that contains `crane/`, `aks-store-demo/` and `loadgen/`) deploys the same stack to a local k3s cluster with `kubectl` and `helm`. It needs no Azure subscription, fork or GitHub secrets. The experiment runners in `eval_scripts/` call it and `teardown-stack.sh` for each workstation run.

### Prerequisites
- A running k3s cluster, with `kubectl` pointing to it (the experiment runners expect the context `local-k3s`).
- `helm`, `bash` and internet access to pull the pinned Helm charts (`kube-prometheus-stack` 93.1.0 and `kepler` 0.6.2). Charts are cached in `helm-charts/` next to the script.
- A node that exposes RAPL counters (Kepler reads them for the power metrics).

### Directory layout
The scripts use the folders next to them, so keep this structure:
```
deploy-stack.sh, teardown-stack.sh            extended Crane
deploy-stack-base.sh, teardown-stack-base.sh  base Crane v0.10.0
crane/            this repository
aks-store-demo/   demo app
loadgen/          Locust and idle-workload manifests (copy of aks-store-demo/loadgen)
crane_base/crane/ unmodified Crane v0.10.0 (base scripts only)
eval_scripts/     experiment runners
```

### Run
```bash
./deploy-stack.sh
```
Run it from the submission root. To use live carbon intensity data, pass your Electricity Maps API key: `ELM_API_KEY=<your-key> ./deploy-stack.sh`. Without a key the stack still deploys. The zone is set by `ELM_ZONE` at the top of the script (default `BG`).

The script then:
1. Deploys the demo app (`pets`), idle workloads and Locust (`loadgen`).
2. Installs `kube-prometheus-stack` (`monitoring`) and Kepler (`kepler`).
3. Installs the Crane CRDs, RBAC, the Electricity Maps secret and `craned` (`crane-system`), using the `*-local.yaml` manifests.
4. Applies the five carbon `RecommendationRule` examples.
5. Deploys the dashboards, registers the cluster in craned and creates a Kepler Grafana dashboard.
6. Prints the pod status of all namespaces.

### Access
The dashboard runs on NodePort 30090, the store front on 30080 and the store admin on 30081. To access the dasboard use the IP of your own node, for example `http://<node-ip>:30090/carbon/`.

### Remove
```bash
./teardown-stack.sh        # asks for confirmation; add --yes to skip
```
This deletes the namespaces `crane-system`, `kepler`, `monitoring`, `pets` and `loadgen`, plus the cluster-wide Crane resources.

The base Crane stack uses `deploy-stack-base.sh` and `teardown-stack-base.sh` in the same way. To run the full evaluation protocol, see `eval_scripts/README.md`.

## 8. Clean up (Azure)

The AKS cluster costs money while it runs. When you are done:

1. Open **Actions → Cleanup infrastructure**.
2. Click **Run workflow**.

The workflow runs `terraform destroy` (with retries) and removes the cluster and its resource group. The Terraform state storage account is not removed. Delete it yourself if you no longer need it.

For documentation of the base Crane project, see [README_base_crane.md](README_base_crane.md).
