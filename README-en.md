# kubernetes_tech-week-unianchieta-2026-10

Content from the presentation "Kubernetes: What It Is, Why It Is So Important, and How It Works in Practice." Technologies and topics covered: Kubernetes, Containers, Docker, Monoliths, Microservices, Cloud Computing, Azure, KEDA, Grafana, Prometheus, Observability...

## References

Useful links:
- Kubernetes: https://kubernetes.io
- KEDA: https://keda.sh
- Grafana: https://grafana.com/
- Prometheus: https://prometheus.io
- Docker Hub: https://hub.docker.com/
- Azure Container Apps: https://learn.microsoft.com/en-us/azure/container-apps/
- Free Grafana Training: https://grafana.com/docs/learning-hub/
- Free Linux Foundation Certifications: https://training.linuxfoundation.org/full-catalog/?_sfm_price=0
- Free Kubernetes Certification - Linux Foundation: https://training.linuxfoundation.org/training/introduction-to-kubernetes/
- Cloud Native Computing Foundation: https://www.cncf.io/
- Helm: https://helm.sh/
- k9s: https://k9scli.io/
- kubectx: https://github.com/ahmetb/kubectx
- kind: https://kind.sigs.k8s.io/

## Example

A deployment in Kubernetes:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: workerhttp
spec:
  selector:
    matchLabels:
      app: workerhttp
  replicas: 1
  template:
    metadata:
      labels:
        app: workerhttp
    spec:
      containers:
        - name: worker
          image: renatogroffe/dotnet10-worker-httprequest:2
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          env:
          - name: EndpointRequest
            value: URL_TESTS
```

Scaling the application:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: workerhttp-scaledobject-cron
spec:
  minReplicaCount: 1
  scaleTargetRef:
    name: workerhttp
  triggers:
  - type: cron
    metadata:
      timezone: America/Sao_Paulo
      start: 31 20 * * *
      end: 32 20 * * *
      desiredReplicas: "5"
```

---

## Event Information

Presentation title: **Kubernetes: What It Is, Why It Is So Important, and How It Works in Practice**

Event: **Tech Week '26 UniAnchieta**

Date: **October 21, 2026 (Wednesday)**

Technologies and topics covered: **Kubernetes, Microsoft Azure, Containers, Docker, Docker Hub, Azure Kubernetes Service, Azure Container Apps, Azure App Service, Azure Container Registry, Azure Container Instances, Cloud Native, Monoliths, Microservices, Messaging, Scalability, Cloud Computing, Helm, KEDA, kind, k9s, kubectx, Grafana, Prometheus, OpenTelemetry, Monitoring, Observability, Azure Monitor, Log Analytics, GitHub Actions, Azure DevOps, WSL, Docker Desktop, Microsoft Artifact Registry, Podman...**

Number of participants: **200 people (estimated)**

The event on LinkedIn: **https://www.linkedin.com/pulse/tech-week-26-unianchieta-quando-universidade-e-mercado-elton-bordim-vkehf/**

Venue: **UniAnchieta - Administrative Building - Avenida Dr. Adoniro Ladeira, 94 - Vila Nova Jundiainópolis - Jundiaí-SP - ZIP Code: 13210-795**

Follow this [**link**](/img/) to view all photos from the presentation.

This talk was delivered together with my friend **Milton Camara (Microsoft MVP)**.

I would like to thank **Elton Bordim (Microsoft MVP)**, **UniAnchieta**, and the other organizers for all their support in allowing us to participate as speakers in this edition of **Tech Week**.

---

![Renato and Milton presenting 1](img/kubernetes-tech-week-09.jpeg)

![Renato and Milton presenting 2](img/kubernetes-tech-week-11.jpeg)

![Renato and Milton presenting 3](img/kubernetes-tech-week-18.jpeg)

![Renato and Milton presenting 4](img/kubernetes-tech-week-12.jpeg)

![Renato and Milton presenting 5](img/kubernetes-tech-week-10.jpeg)

![Renato and Milton presenting 6](img/kubernetes-tech-week-06.jpeg)

![Renato and Milton presenting 7](img/kubernetes-tech-week-29.jpeg)

![Closing](img/kubernetes-tech-week-20.jpeg)

![Agenda](img/agenda-tech-week.png)

![LinkedIn](img/linkedin-01.png)
