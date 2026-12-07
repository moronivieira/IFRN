# Aula 04 - Services101: Abstração e Exposição de Rede

## Objetivos da Aula
Expor aplicações web externamente ou internamente no cluster utilizando os tipos de **Services**: `ClusterIP`, `NodePort`, `LoadBalancer` e `Headless`.

<p align="center">
  <img src="https://zesty.co/wp-content/uploads/2025/03/service-1.png" alt="Services Kubernetes" width="50%">
</p>



### 1. Criando um Service do tipo ClusterIP (Interno)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: meu-servico-interno
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

### 2. Expondo com NodePort (Acesso Externo no Minikube)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: meu-servico-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

### 3. Definindo a porta
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app.kubernetes.io/name: proxy
spec:
  containers:
  - name: nginx
    image: nginx:stable
    ports:
      - containerPort: 80
        name: http-web-svc
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app.kubernetes.io/name: proxy
  ports:
  - name: name-of-service-port
    protocol: TCP
    port: 80
    targetPort: http-web-svc
```

### 4. Escolha da porta
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - port: 80
      # Por padrão e por conveniência, a `targetPort` é definida com
      # o mesmo valor do campo `port`.
      targetPort: 80
      # Campo opcional
      # Por padrão e por conveniência, a camada de gerenciamento do Kubernetes
      # alocará uma porta de um intervalo (padrão: 30000-32767)
      nodePort: 30007
```

### 5. Verificando os EndpointSlices
```bash
kubectl get endpointslices -n <namespace>

```


Obtenha a URL de acesso no Minikube:
```bash
minikube service meu-servico-nodeport --url
```

### 6. Service Discovery e DNS Interno
Dentro de qualquer Pod no cluster, os serviços podem ser acessados via DNS no formato:
`<nome-do-servico>.<namespace>.svc.cluster.local`
