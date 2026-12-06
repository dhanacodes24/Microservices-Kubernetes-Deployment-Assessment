# Microservices on Kubernetes (Minikube)

Four containerized Node.js microservices deployed on Minikube with Kubernetes Deployments and ClusterIP Services, plus an optional Ingress.

The application code comes from my previous Docker microservices task and is available at:
https://github.com/dhanacodes24/Microservices-Task (folder `Microservices/`).

## Architecture

| Service | Port | Endpoints |
|---|---|---|
| user-service | 3000 | `GET /users`, `GET /health` |
| product-service | 3001 | `GET /products`, `GET /health` |
| order-service | 3002 | `GET /orders`, `POST /orders`, `GET /health` |
| gateway-service | 3003 | `GET /api/users`, `GET /api/products`, `GET /api/orders`, `POST /api/orders`, `GET /health` |

- All four Services are type **ClusterIP**.
- The gateway calls the other services by Kubernetes service name (`http://user-service:3000`, `http://product-service:3001`, `http://order-service:3002`), so the Service names must stay exactly as defined here (cluster DNS service discovery).
- Every Deployment has resource requests/limits, environment variables, liveness and readiness probes (`/health`), and `app: <name>` labels and selectors.



## Repo structure

```

Microservices-Kubernetes-Deployment-Assessment/
├├── LICENSE
├── Microservices
│   ├── docker-compose.yml
│   ├── gateway-service
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   ├── order-service
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   ├── product-service
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   └── user-service
│       ├── Dockerfile
│       ├── app.js
│       └── package.json
├── README.md
├── screenshots
│   ├── logs.png
│   ├── pods.png
│   ├── screenshots.pdf
│   └── service-test.png
└── submission
    ├── deployments
    │   ├── gateway-service.yaml
    │   ├── order-service.yaml
    │   ├── product-service.yaml
    │   └── user-service.yaml
    ├── ingress
    │   └── ingress.yaml
    ├── screenshots
    │   ├── README.md
    │   ├── logs.png
    │   ├── pods.png
    │   └── service-test.png
    └── services
        ├── gateway-service.yaml
        ├── order-service.yaml
        ├── product-service.yaml
        └── user-service.yaml


```

## Submission structure

```
submission/
├── deployments/   user-service.yaml  product-service.yaml  order-service.yaml  gateway-service.yaml
├── services/      user-service.yaml  product-service.yaml  order-service.yaml  gateway-service.yaml
├── ingress/       ingress.yaml   (bonus)
├── screenshots/   screenshots.pdf  (+ pods.png, logs.png, service-test.png)
└── README.md
```

## Prerequisites

macOS with Docker Desktop (running), Minikube, kubectl, and a clone of the application repo:

```
git clone https://github.com/dhanacodes24/Microservices-Task.git
cd Microservices-Task
```

## 1. Prepare: free the ports

Old docker-compose containers from the earlier Docker task publish ports 3000-3003 on the Mac and would clash with port-forward tests.

```
cd Microservices && docker-compose down && cd ..
docker ps
lsof -nP -iTCP:3000-3003 -sTCP:LISTEN
```

## 2. Start Minikube

```
minikube start --driver=docker
minikube status
kubectl get nodes
```

Expected: host, kubelet and apiserver `Running`; node `minikube` is `Ready`.

## 3. Build the images inside Minikube

Run from the root of the cloned repo. The images are built in Minikube's Docker so Kubernetes can use them without a registry (the manifests use `imagePullPolicy: Never`).

```
eval $(minikube docker-env)
export DOCKER_BUILDKIT=0
docker build -t user-service:1.0    Microservices/user-service
docker build -t product-service:1.0 Microservices/product-service
docker build -t order-service:1.0   Microservices/order-service
docker build -t gateway-service:1.0 Microservices/gateway-service
docker images | grep ":1.0"
```

## 4. Deploy with kubectl apply -f

Run from the folder that contains `deployments/` and `services/` (the submission folder):

```
kubectl apply -f deployments/
kubectl apply -f services/
kubectl get pods
kubectl get svc
```

Expected: four pods `1/1 Running` and four ClusterIP services on ports 3000-3003.

Extra checks:

```
kubectl get deployments -o wide
kubectl get endpoints
kubectl describe deployment gateway-service
```

## 5. Test the services

### Using kubectl port-forward

In terminal tab 1 (keep it open):

```
kubectl port-forward svc/gateway-service 3003:3003
```

In terminal tab 2:

```
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

Observed results:

- `/health` -> `{"status":"Gateway Service is healthy"}`
- `/api/users` -> `[{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]`
- `/api/products` -> `[{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]`
- `/api/orders` -> `[]` (the order service stores orders in memory, so the list is empty until an order is created)

These responses prove the gateway reaches all three backend services inside the cluster.

### Using service names from inside the cluster

```
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- curl -s http://user-service:3000/users
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- curl -s http://gateway-service:3003/api/products
```

Both return the expected JSON, which confirms service discovery by name. A kubectl warning about attaching to the pod is harmless: the short-lived pod exits before kubectl attaches and the output is streamed from its logs instead.

### Logs

```
kubectl logs deploy/gateway-service
kubectl logs deploy/user-service
```

Observed: `Gateway service running on port 3003` and `User service running on port 3000`.

## 6. Bonus: Ingress

```
minikube addons enable ingress
kubectl get pods -n ingress-nginx
kubectl apply -f ingress/ingress.yaml
kubectl get ingress
```

On macOS with the Docker driver, keep a tunnel running in a separate tab and map the host name:

```
minikube tunnel
echo "127.0.0.1 microservices.local" | sudo tee -a /etc/hosts
```

Routing rules (host `microservices.local`):

| Path | Backend |
|---|---|
| `/api/users` | user-service:3000 |
| `/api/products` | product-service:3001 |
| `/api/orders` | order-service:3002 |
| `/` | gateway-service:3003 |

Test:

```
curl http://microservices.local/api/users
curl http://microservices.local/api/products
curl http://microservices.local/api/orders
curl http://microservices.local/health
```

All four routes returned the expected responses.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `kubectl` says connection to 127.0.0.1 refused | Minikube is stopped | `minikube start --driver=docker` |
| `docker build` fails with `ERROR [internal] booting buildkit ... 404 page not found` | The buildx builder cannot run against Minikube's Docker | `export DOCKER_BUILDKIT=0` and rebuild, or use `minikube image build -t <name>:1.0 <folder>` |
| `ErrImageNeverPull` / `ImagePullBackOff` | Image not built inside Minikube or tag differs | Run `eval $(minikube docker-env)` in the same terminal tab, rebuild, check `docker images | grep :1.0` |
| `CrashLoopBackOff` | App fails to start | `kubectl logs <pod>` and `kubectl describe pod <pod>` |
| Pod `0/1` Running | Readiness probe failing | `kubectl describe pod <pod>` (Events); test `/health` through port-forward |
| Gateway returns `Error fetching users/products/orders` | Service name or port does not match what the gateway calls | `kubectl get svc`: names must be user-service:3000, product-service:3001, order-service:3002 |
| Service has no endpoints | Selector does not match pod labels | `kubectl get endpoints`; labels must be `app: <name>` |
| port-forward `address already in use` | Old container or process on the port | `docker ps`, `docker stop <name>`, or forward to another local port (e.g. `8080:3003`) |
| Changes to YAML have no effect | Not re-applied | `kubectl apply -f ...` and `kubectl rollout restart deploy/<name>` |

## Screenshots

All screenshots are in the `screenshots/` folder. They are combined in `screenshots/screenshots.pdf`, and the three required images are also provided as PNG files.

| Screenshot | Shows |
|---|---|
| `pods.png` | `kubectl get pods` and `kubectl get svc`: four pods Running, four ClusterIP services |
| `logs.png` | Gateway and user-service logs |
| `service-test.png` | Port-forward and curl results through the gateway |
| `screenshots.pdf` | All of the above plus Minikube status, images, deployments/endpoints, in-cluster test and the ingress test |

