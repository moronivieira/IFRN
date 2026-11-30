# Aula 03 - Deployment101: Gerenciamento do Ciclo de Vida da Aplicação

## Objetivos da Aula
Aprender a gerenciar a implantação de aplicações com **Deployments**, lidando com atualizações sem indisponibilidade (*Rolling Updates*) e reversões (*Rollbacks*).

<p align="center">
  <img src="https://cdn.sanity.io/images/wlxwimgv/production/d6cf41b29589414b6dede9a30a5cb63eece006fd-1920x1080.jpg?w=1400&fit=max&auto=format" alt="Texto Alternativo" width="50%">
</p>


### 1. Criando um Deployment
Crie o manifesto `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.30
        ports:
        - containerPort: 80
```

Aplique a implantação:
```bash
kubectl apply -f deployment.yaml --record
kubectl get deployments
```

### 2. Atualizando a Versão da Aplicação (Rolling Update)
Atualize a imagem do Nginx da versão `1.30` para a `1.31.10`:
```bash
kubectl set image deployment/web-app nginx=nginx:1.31 --record
kubectl rollout status deployment/web-app
```

### 3. Inspecionando o Histórico de Implantação
```bash
kubectl rollout history deployment/web-app
```

### 4. Revertendo uma Atualização (Rollback)
Caso uma nova versão apresente problemas, reverta para a versão estável anterior:
```bash
kubectl rollout undo deployment/web-app
```
### 5. Ataulização o Deployment
Atualizar os pods nginx para a versão nginx:1.31 para a versão nginx:1.30
```
kubectl set image deployment.v1.apps/web-app nginx=nginx:1.30
```

### 6. Edite o deployment diretamente e mude para a imagem para nginx:1.31
```
kubectl edit deployment/web-app
```

### 7. Execute `kubectl get rs` para verificar que o Deployment atualizou os Pods. 
```
kubectl get rs
```


### 8. Exclusão dos Recursos
```bash
kubectl delete deployment web-app
```
