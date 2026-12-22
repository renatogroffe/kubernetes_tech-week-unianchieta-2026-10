# kubernetes_tech-week-unianchieta-2026-10
Conteúdos da apresentação "Kubernetes: o que é, por que é tão importante e como funciona na prática?". Tecnologias e tópicos abordados: Kubernetes, Containers, Docker, Monolitos, Microservices, Cloud Computing, Azure, KEDA, Grafana, Prometheus, Observabilidade...

## Referências

Link úteis:
- Kubernetes: https://kubernetes.io
- KEDA: https://keda.sh
- Grafana: https://grafana.com/
- Prometheus: https://prometheus.io
- Docker Hub: https://hub.docker.com/
- Azure Container Apps: https://learn.microsoft.com/en-us/azure/container-apps/
- Treinamentos Gratuitos Grafana: https://grafana.com/docs/learning-hub/
- Certificações Gratuitas da Linux Foundation: https://training.linuxfoundation.org/full-catalog/?_sfm_price=0
- Certificação Gratuita Kubernetes - Linux Foundation: https://training.linuxfoundation.org/training/introduction-to-kubernetes/
- Cloud Native Computing Foundation: https://www.cncf.io/
- Helm: https://helm.sh/
- k9s: https://k9scli.io/
- kubectx: https://github.com/ahmetb/kubectx
- kind: https://kind.sigs.k8s.io/

## Exemplo

Um deployment em Kubernetes:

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

Escalando a aplicação:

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

## Informações sobre o evento

Título da apresentação: **Kubernetes: o que é, por que é tão importante e como funciona na prática?**

Evento: **Tech Week ’26 UniAnchieta**

Data: **21/10/2026 (quarta-feira)**

Tecnologias e tópicos abordados: **Kubernetes, Microsoft Azure, Containers, Docker, Docker Hub, Azure Kubernetes Service, Azure Container Apps, Azure App Service, Azure Container Registry, Azure Container Instances, Cloud Native, Monolitos, Microservices, Mensageria, Escalabilidade, Cloud Computing, Helm, KEDA, kind, k9s, kubectx, Grafana, Prometheus, OpenTelemetry, Monitoramento, Observabilidade, Azure Monitor, Log Analytics, GitHub Actions, Azure DevOps, WSL, Docker Desktop, Microsoft Artifact Registry, Podman...**

Número de participantes: **200 pessoas (estimativa)**

O evento no LinkedIn: **https://www.linkedin.com/pulse/tech-week-26-unianchieta-quando-universidade-e-mercado-elton-bordim-vkehf/**

Local: **UniAnchieta - Prédio Administrativo - Avenida Dr. Adoniro Ladeira, 94 - Vila Nova Jundiainópolis - Jundiaí-SP - CEP: 13210-795**

Acesse este [**link**](/img/) para visualizar todas as fotos da apresentação.

Esta palestra foi realizada em conjunto com meu amigo **Milton Camara (Microsoft MVP)**.

Deixo aqui meus agradecimentos ao **Elton Bordim (Microsoft MVP)**, à **UniAnchieta** e demais organizadores por todo o apoio para que participássemos como palestrantes desta edição do **Tech Week**.

---

![Renato e Milton palestrando 1](img/kubernetes-tech-week-09.jpeg)

![Renato e Milton palestrando 2](img/kubernetes-tech-week-11.jpeg)

![Renato e Milton palestrando 3](img/kubernetes-tech-week-18.jpeg)

![Renato e Milton palestrando 4](img/kubernetes-tech-week-12.jpeg)

![Renato e Milton palestrando 5](img/kubernetes-tech-week-10.jpeg)

![Renato e Milton palestrando 6](img/kubernetes-tech-week-06.jpeg)

![Renato e Milton palestrando 7](img/kubernetes-tech-week-29.jpeg)

![Encerramento](img/kubernetes-tech-week-20.jpeg)

![Agenda](img/agenda-tech-week.png)

![LinkedIn](img/linkedin-01.png)