# JumpToTech | NexaMarket — Docker, CI and Kubernetes

Практический курс для начинающих. Используйте собственный AWS sandbox и собственный GitHub repository. Не используйте AWS root, чужие credentials или production cluster. AWS EKS, EC2 и EBS платные. Все команды выполняются из корня проекта, в Bash (на Mac можно открыть `bash`).

## 1. Architecture and concepts

Frontend: React/Vite, NGINX, port 8080. Backend: Node.js/TypeScript, port 4000. PostgreSQL 16, port 5432. NGINX проксирует `/api/` на backend Service. ECR хранит образы, а не работающие контейнеры.

![Docker](images/docker.webp)

Dockerfile — инструкция сборки; Image — пакет; Container — экземпляр Image. `docker build` собирает, `docker run` запускает.

![Self-healing](images/self-healing.webp)

Kubernetes поддерживает desired state. Kubelet перезапускает контейнеры, ReplicaSet заменяет удалённые Pods. Размещение на разных Nodes не гарантируется без дополнительных правил.

![Architecture](images/architecture.png)

API Server принимает запросы, etcd хранит состояние, controllers согласуют состояние, Scheduler выбирает Node, kubelet через containerd запускает контейнеры. AWS управляет EKS control plane. Схема концептуальная.

![Deployment](images/deployment.webp)

Deployment управляет ReplicaSets и обновлениями; ReplicaSet поддерживает количество Pods. Service даёт стабильный DNS/IP для готовых Pods. Namespace группирует ресурсы, ConfigMap хранит конфигурацию, Secret — чувствительные значения (не шифруются просто благодаря base64), StatefulSet обеспечивает стабильную идентичность PostgreSQL, PVC запрашивает диск, Job выполняет конечную задачу.

## 2. Clone and run locally (no AWS required)

Install Git, Docker Desktop with Compose, AWS CLI, kubectl, eksctl, GitHub CLI, Python 3 and OpenSSL as needed. For local Node development use Node 22.

```bash
git clone https://github.com/jumptotechschooldevops/nexamarket-ecommerce.git
cd nexamarket-ecommerce
cp .env.example .env
docker compose up -d --build
docker compose ps
docker compose logs migrate
docker compose --profile seed run --rm seed
```

Open http://localhost:8080. Demo account: alex.johnson@nexamarket.test / Passw0rd!2026. Publicly known demo password: never expose this seeded app to the Internet. For local shutdown `docker compose down`; add `-v` only to intentionally delete local DB data. If port conflicts occur, stop conflicting local services or change the corresponding host ports in `.env`.

## 3. GitHub CI

Use a private student repository (fork if permitted, or import source into your own private repo). Never give students write access to the instructor repository with a self-hosted runner. Disable Actions until your own settings are configured. GitHub Actions workflow: `.github/workflows/ci.yml`.

Frontend runs npm ci, lint, tests, build; backend runs npm ci and unit tests. SonarQube runs on main on a dedicated self-hosted Linux x64 runner labeled `sonarqube`. Review gates builds. Docker builds linux/amd64 images; Trivy scans HIGH/CRITICAL (currently exit-code 0, report only). Main pushes SHA and latest tags to ECR via OIDC. PRs do not publish. Do not interpret a green workflow as vulnerability-free. Restore exit-code 1 after remediation. The older demo-setup workflows are not active; do not copy them over the current workflow.

### SonarQube and runner

Use a dedicated trusted Ubuntu x86_64 EC2 instance (e.g. 2 vCPU/8 GiB, 30 GiB disk), restrict SSH to your IP. Install Docker Engine using official Ubuntu instructions, plus curl, jq, unzip, git. Do not expose port 9000 publicly.

```bash
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072
sudo docker run -d --name sonarqube --restart unless-stopped --ulimit nofile=131072:131072 --ulimit nproc=8192:8192 -p 127.0.0.1:9000:9000 -v sonarqube_data:/opt/sonarqube/data -v sonarqube_extensions:/opt/sonarqube/extensions -v sonarqube_logs:/opt/sonarqube/logs sonarqube:community
curl -fsS http://127.0.0.1:9000/api/system/status
```

Persist sysctl settings in `/etc/sysctl.d/99-sonarqube.conf` if keeping the server. From your workstation open an SSH tunnel: `ssh -i /path/to/key.pem -N -L 9001:127.0.0.1:9000 ubuntu@YOUR_EC2_IP`. Browse http://localhost:9001, change initial admin password, create projects `nexamarket-frontend` and `nexamarket-backend`, generate an analysis token authorized for both. GitHub Settings → Actions → Runners → New self-hosted runner → Linux x64. Follow the generated download/checksum/config commands under a dedicated unprivileged user, use label `sonarqube` and work folder `_work`. Install/start the runner service using `svc.sh` as instructed by GitHub. No sudo, Docker group or AWS credentials for the runner user. Only trusted private repositories; stop the runner when not needed. Never paste registration or analysis tokens into Git.

### ECR and OIDC

Use AWS CLI authenticated with an authorized non-root identity (e.g. SSO). Set your own region/account/repository:

```bash
export AWS_REGION=us-east-2
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export REPO=YOUR_OWNER/YOUR_REPO
aws sts get-caller-identity
aws ecr create-repository --repository-name nexamarket-ecommerce-frontend --region "$AWS_REGION"
aws ecr create-repository --repository-name nexamarket-ecommerce-backend --region "$AWS_REGION"
gh auth login
gh api "repos/$REPO/actions/oidc/customization/sub"
```

In AWS IAM create (or reuse) OIDC identity provider `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`. Create a role for web identity. Trust only your repository main branch. If API returns `sub_claim_prefix`, use that exact prefix followed by `:ref:refs/heads/main` for the default branch subject; otherwise verify your actual subject configuration (legacy default `repo:OWNER/REPO:ref:refs/heads/main`). Never use a wildcard for all repositories. Example trust policy (replace placeholders):

```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Federated":"arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"},"Action":"sts:AssumeRoleWithWebIdentity","Condition":{"StringEquals":{"token.actions.githubusercontent.com:aud":"sts.amazonaws.com","token.actions.githubusercontent.com:sub":"EXACT_SUBJECT"}}}]}
```

Attach an inline permissions policy: `ecr:GetAuthorizationToken` on `*`; `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, `ecr:PutImage` only on your two repository ARNs `arn:aws:ecr:REGION:ACCOUNT_ID:repository/nexamarket-ecommerce-frontend` and backend equivalent. Trust and permissions are separate. Do not use the older hardcoded demo-setup policies unchanged.

GitHub Settings → Secrets and variables → Actions:

| Secrets | Value |
|---|---|
| AWS_ROLE_ARN | Your IAM role ARN |
| SONAR_TOKEN | Your analysis token |
| SONAR_HOST_URL | http://127.0.0.1:9000 (runner on same EC2) |

| Variables | Value |
|---|---|
| AWS_REGION | Your region |
| ECR_REPOSITORY_FRONTEND | nexamarket-ecommerce-frontend |
| ECR_REPOSITORY_BACKEND | nexamarket-ecommerce-backend |

Enable Actions, run CI via workflow_dispatch on main. Inspect each job. Verify published images:

```bash
aws ecr describe-images --repository-name nexamarket-ecommerce-frontend --region "$AWS_REGION"
aws ecr describe-images --repository-name nexamarket-ecommerce-backend --region "$AWS_REGION"
```

## 4. Kubernetes cluster

Use an existing authorized lab cluster or create your own dedicated EKS cluster with standard managed x86_64 nodes (not Auto Mode for this example). Example (billable):

```bash
eksctl create cluster --name nexamarket-lab --region "$AWS_REGION" --nodegroup-name lab --node-type t3.medium --nodes 2 --managed
aws eks update-kubeconfig --name nexamarket-lab --region "$AWS_REGION"
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
kubectl get csinodes -o custom-columns='NODE:.metadata.name,DRIVERS:.spec.drivers[*].name'
```

Before deploying, install/configure Amazon EBS CSI add-on with its own IAM permissions (EKS console → Add-ons → Amazon EBS CSI Driver; configure Pod Identity or IRSA as documented by AWS). Ensure the node IAM role permits ECR pulls (e.g. AmazonEC2ContainerRegistryPullOnly). Ensure a StorageClass with provisioner `ebs.csi.aws.com` exists for standard nodes, using gp3, WaitForFirstConsumer, preferably Delete for disposable labs. If none exists, create the following after driver is operational:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nexamarket-lab-gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: 'true'
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

Save as `/tmp/nexamarket-storage.yaml`, apply it with `kubectl apply -f /tmp/nexamarket-storage.yaml`. Do not use this standard-node setup unchanged on a mixed Auto Mode cluster. For the instructor's existing mixed cluster use the separately prepared `k8s/lesson` manifests.

## 5. Prepare student manifests

The `k8s/student` directory is a portable template, not the older production overlays. Use the exact successful CI SHA tag from both ECR repos, not an arbitrary commit or latest. Set the actual StorageClass name.

```bash
export IMAGE_TAG=YOUR_SUCCESSFUL_CI_SHA
export STORAGE_CLASS=nexamarket-lab-gp3
export ECR_REGISTRY="$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
mkdir -p "$HOME/.nexamarket-student"
chmod 700 "$HOME/.nexamarket-student"
cp k8s/student/*.yaml "$HOME/.nexamarket-student/"
python3 - <<'PY'
import os,pathlib
p=pathlib.Path.home()/'.nexamarket-student'
for f in p.glob('*.yaml'):
 s=f.read_text()
 for k,v in {'REPLACE_FRONTEND_IMAGE':os.environ['ECR_REGISTRY']+'/nexamarket-ecommerce-frontend:'+os.environ['IMAGE_TAG'],'REPLACE_BACKEND_IMAGE':os.environ['ECR_REGISTRY']+'/nexamarket-ecommerce-backend:'+os.environ['IMAGE_TAG'],'REPLACE_STORAGE_CLASS':os.environ['STORAGE_CLASS']}.items(): s=s.replace(k,v)
 f.write_text(s)
PY
export LAB="$HOME/.nexamarket-student"
```

Check context and ensure `nexamarket` does not already exist. Generate secrets only once per fresh database; do not regenerate while reusing its PVC. Do not print or commit this file.

```bash
umask 077
DB_PASSWORD=$(openssl rand -hex 16)
JWT_SECRET=$(openssl rand -hex 32)
cat > "$LAB/03-secret.yaml" <<YAML
apiVersion: v1
kind: Secret
metadata:
  name: nexamarket-secrets
  namespace: nexamarket
type: Opaque
stringData:
  POSTGRES_USER: nexamarket
  POSTGRES_PASSWORD: $DB_PASSWORD
  POSTGRES_DB: nexamarket
  DATABASE_URL: postgres://nexamarket:$DB_PASSWORD@nexamarket-postgres:5432/nexamarket
  JWT_SECRET: $JWT_SECRET
YAML
unset DB_PASSWORD JWT_SECRET
umask 022
```

## 6. Deploy in order

Do not apply the entire directory at once. Stop on any error. Commands are separate so you can inspect results.

```bash
kubectl apply -f "$LAB/01-namespace.yaml"
kubectl apply -f "$LAB/02-configmap.yaml"
kubectl apply -f "$LAB/03-secret.yaml"
kubectl apply -f "$LAB/04-postgres-service.yaml"
kubectl apply -f "$LAB/05-postgres-statefulset.yaml"
kubectl rollout status statefulset/nexamarket-postgres -n nexamarket --timeout=300s
kubectl get pvc -n nexamarket
kubectl apply -f "$LAB/06-migrations-configmap.yaml"
kubectl apply -f "$LAB/07-migrate-job.yaml"
kubectl wait --for=condition=complete job/nexamarket-db-migrate -n nexamarket --timeout=300s
kubectl logs job/nexamarket-db-migrate -n nexamarket
kubectl apply -f "$LAB/08-seed-job.yaml"
kubectl wait --for=condition=complete job/nexamarket-db-seed -n nexamarket --timeout=300s
kubectl apply -f "$LAB/10-backend-service.yaml"
kubectl apply -f "$LAB/09-backend-deployment.yaml"
kubectl rollout status deployment/nexamarket-backend -n nexamarket --timeout=300s
kubectl apply -f "$LAB/12-frontend-service.yaml"
kubectl apply -f "$LAB/11-frontend-deployment.yaml"
kubectl rollout status deployment/nexamarket-frontend -n nexamarket --timeout=300s
kubectl get pods,deploy,rs,svc,pvc,jobs -n nexamarket
kubectl port-forward svc/nexamarket-frontend 8080:8080 -n nexamarket
```

Open http://localhost:8080. Port-forward selects a Pod; it is not an Internet load balancer. Migration SQL is mounted via ConfigMap because the current runtime Dockerfile does not copy SQL files. Regenerate ConfigMap if SQL changes (`kubectl create configmap nexamarket-migrations -n nexamarket --from-file=backend/src/db/migrations/ --dry-run=client -o yaml > "$LAB/06-migrations-configmap.yaml"`). Permanent future fix: copy `src/db/migrations` into `/app/dist/db/migrations` in runtime image and rebuild. Do not use the seeded application publicly.

## 7. Self-healing and troubleshooting

```bash
kubectl get pods -n nexamarket -o wide
kubectl get rs -n nexamarket
kubectl scale deployment/nexamarket-frontend --replicas=3 -n nexamarket
kubectl rollout status deployment/nexamarket-frontend -n nexamarket
kubectl get pods -n nexamarket -l app=frontend
kubectl delete pod YOUR_FRONTEND_POD -n nexamarket
kubectl get pods -n nexamarket -w
```

Ctrl+C stops watch. Scale back to 2 after demo. A deleted Pod is replaced; a crashed container may restart in the same Pod. Three replicas do not guarantee three separate nodes.

| Symptom | Check |
|---|---|
| Pending | describe pod; PVC, CSI, requests, node architecture |
| ImagePullBackOff | image URI/tag, ECR node role, network |
| CrashLoopBackOff | logs --previous, env, DB connection |
| Job failed | job logs, SQL mount, database readiness; delete failed Job before recreating after fix |
| Running but not Ready | readiness probe, DB connectivity |
| Service not reachable | selector, targetPort, EndpointSlices |

```bash
kubectl get events -n nexamarket --sort-by=.metadata.creationTimestamp
kubectl describe pod YOUR_POD -n nexamarket
kubectl logs YOUR_POD -n nexamarket
kubectl logs YOUR_POD -n nexamarket --previous
kubectl get endpointslices -n nexamarket
kubectl describe pvc -n nexamarket
```

## 8. Cleanup and homework

Only in your own lab, after checking context: `kubectl delete namespace nexamarket` deletes application resources and PVCs. Retain volumes may remain billable; inspect PVs and EBS volumes and remove only your own disposable resources. If you created a dedicated cluster, `eksctl delete cluster --name nexamarket-lab --region "$AWS_REGION" --wait`. Stop/delete dedicated Sonar EC2 and associated storage when no longer needed; stop runner service first. ECR images also incur storage charges; delete only your own disposable repos/images. Never delete instructor/shared cluster resources.

Homework: clone, run Compose, explain CI, deploy to own lab if AWS budget permits, scale frontend, delete one frontend Pod, record replacement and explain Service DNS. Submit screenshots without secrets or tokens. Local Compose and theory are sufficient if no AWS account.

Official references: [Docker](https://docs.docker.com/get-started/), [Kubernetes concepts](https://kubernetes.io/docs/concepts/), [EKS EBS CSI](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html), [GitHub OIDC AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws), [GitHub self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners).

This guide and portable YAML were statically prepared from the supplied source snapshot; live AWS execution has not been verified. Existing `MASTERCLASS.md` and `k8s/README.md` describe advanced legacy GitOps setup, not this beginner lab.
