☸️ -Kubernetes-Day-5-ConfigMaps-Secrets

📌 Overview

Day 5 focused on how Kubernetes manages application configuration and sensitive information separately from application code.

Topics Covered
ConfigMaps
Secrets
Environment variables
envFrom
ConfigMap → Pod
Secret → Pod
Kubernetes YAML manifests
Basic Secret security concepts
🟦 1. ConfigMap

A ConfigMap stores non-sensitive configuration data.

I created:

app-config

with:

APP_NAME=MyNginxApp
APP_ENV=development
APP_VERSION=1.0
Create ConfigMap
kubectl create configmap app-config \
  --from-literal=APP_NAME=MyNginxApp \
  --from-literal=APP_ENV=development \
  --from-literal=APP_VERSION=1.0
Verify
kubectl get configmap app-config
kubectl describe configmap app-config
📦 2. Using ConfigMap in a Pod

I created a Pod using a YAML manifest:

apiVersion: v1
kind: Pod
metadata:
  name: config-test
spec:
  containers:
    - name: nginx
      image: nginx
      envFrom:
        - configMapRef:
            name: app-config

Then:

kubectl apply -f config-test.yaml

I verified the configuration inside the container:

kubectl exec config-test -- env

Result:

APP_NAME=MyNginxApp
APP_VERSION=1.0
APP_ENV=development
🔐 3. Kubernetes Secret

A Secret is intended for sensitive information.

I created:

db-secret

containing:

DB_USERNAME=admin
DB_PASSWORD=MyPassword123
Create Secret
kubectl create secret generic db-secret \
  --from-literal=DB_USERNAME=admin \
  --from-literal=DB_PASSWORD=MyPassword123
Verify
kubectl get secret db-secret
kubectl describe secret db-secret

The Secret description showed the data size, rather than displaying the actual values.

🔐 4. Using Secret in a Pod

I created another Pod:

apiVersion: v1
kind: Pod
metadata:
  name: secret-test
spec:
  containers:
    - name: nginx
      image: nginx
      envFrom:
        - secretRef:
            name: db-secret

Then:

kubectl apply -f secret-test.yaml

I verified the environment:

kubectl exec secret-test -- env

The container received:

DB_USERNAME=admin
DB_PASSWORD=MyPassword123
🧠 ConfigMap vs Secret
	ConfigMap	Secret
Purpose	Configuration	Sensitive data
Example	Application environment	Database password
Kubernetes object	✅	✅
Can be used as environment variables	✅	✅
Can be mounted as files	✅	✅
Easy way to remember
ConfigMap → Configuration
Secret    → Sensitive configuration
⚠️ Security Note

Kubernetes Secrets should not be treated as automatically encrypted simply because they are Secrets.

Base64 encoding ≠ encryption.

Production environments require additional security measures such as:

RBAC
Encryption at rest
Restricted Secret access
Proper secret-management solutions
Never committing real credentials to GitHub
🧠 Day 5 Architecture
                    Kubernetes
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
        ConfigMap                Secret
             │                     │
       App configuration      Sensitive data
             │                     │
             └──────────┬──────────┘
                        ▼
                       Pod
                        │
                    Container
                        │
                   Application
📈 Kubernetes Progress
Day 1 — Pods & Kubernetes Basics          ✅
Day 2 — Deployments & ReplicaSets         ✅
Day 3 — Services & Networking             ✅
Day 4 — Labels & Selectors                ✅
Day 5 — ConfigMaps & Secrets              ✅
🚀 Key Takeaway
ConfigMaps separate application configuration from application code, while Secrets provide a Kubernetes mechanism for supplying sensitive configuration to workloads.

Continuing my Kubernetes journey through:

Learn → Build → Troubleshoot → Verify → Document.

##Screnshots


<img width="959" height="566" alt="Screenshot 2026-08-17 231113" src="https://github.com/user-attachments/assets/e6969699-118c-474c-8134-169ebdd80267" />

<img width="959" height="559" alt="Screenshot 2026-08-17 231121" src="https://github.com/user-attachments/assets/2d65e887-4272-40ba-b2f1-a4ef2463c93b" />

<img width="959" height="557" alt="Screenshot 2026-08-17 231128" src="https://github.com/user-attachments/assets/5af3e28f-e5a8-4c57-8490-45e56c1f7966" />
<img width="959" height="566" alt="Screenshot 2026-08-17 231136" src="https://github.com/user-attachments/assets/26dbbb83-6475-4c77-9b0f-8d2429003eec" />

<img width="959" height="565" alt="Screenshot 2026-08-17 231146" src="https://github.com/user-attachments/assets/6a22fa9a-0851-4f31-9be6-a5ef01872342" />



