# Aula 05 - Configurando Volume no Pod


## Objetivos da Aula
Compreender de forma prática a configuração de volumes em Pods Kubernetes

<p align="center">
  <img src="https://medium.com/@ravipatel.it/introduction-to-kubernetes-persistent-volumes-pv-and-persistent-volume-claims-pvc-2a7d0eff0a92" width="50%">


### 1. Crie um arquivo index.html 
```Bash
Considere que está utilizando o sudo para se tornar superusuário
sudo mkdir /mnt/data
```

No diretório /mnt/data, crie um arquivo index.html
```Bash
cd /mnt/data
touch index.html
sudo sh -c "echo 'Hello Kubernetes Storage' > /mnt/data/index.html"
``` 
Verifique o conteúdo do arquivo index.html
```Bash
cat /mnt/data/index.html
```
### 2. Crie um Volume Persistente no Kubernetes
crie um <i>hostPath</i> PersistentVolume.
Em uma cluster em produção, não é recomendado utilizar um hostpath.  Um administrador de cluster provisiona um recurso de rede como um disco persistente no Google Computing Engine (GKE), um compartilhamento NFS ou um volume na Amazon Elastic Block Store.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: task-pv-volume
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
```
O arquivo de configuração especifica que o volume está em /mnt/data. A configuração também especifica um tamanho de 10 <b>gibibytes</b> e um modo de acesso de <b>ReadWriteOnce</b>, o que significa que o volume pode ser montado como leitura-gravação por um único nó. Ele define o StorageClass como manual para o PersistentVolume, que será usado para vincular solicitações de PersistentVolumeClaim a este PersistentVolume.

Verique se o volume persistente foi criado 
```Bash
kubectl get pv task-pv-volume
```
### 3. Criar uma reivindicação de volume persistente

O próximo passo é criar um VolumePersistentClaim, os Pods usam o PersistentVolumeClaim para realizar a requisição de VolumePersistent. Essa requisição pode ser de parte do volume ou de todo.
Outro detalhe importante é realizar a solicitação verificando o mesmo modo de acesso configurado no VolumePersistent. No exemplo a seguir é criado um PersistentVolumeClaim para um volume de pelo menos três <b>gibytes</b> que pode fornecer acesso a leitura e gravação para no máximo um Nó por vez.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```
Verifique novamente o PersistentVolume

```Bash
kubectl get pv task-pv-volume
```
A saída deve mostrar o STATUS de <b>BOUND</b>
```bash 
NAME             CAPACITY   ACCESSMODES   RECLAIMPOLICY   STATUS    CLAIM                   STORAGECLASS   REASON    AGE
task-pv-volume   10Gi       RWO           Retain          Bound     default/task-pv-claim   manual                   2m
```

Verifique o VolumePersistentClaim
```Bash
kubectl get pvc task-pv-claim
```
A saída mostra que o PersistentVolumeClaim está vinculado ao seu PersistentVolume, task-pv-volume.

```bash
NAME            STATUS    VOLUME           CAPACITY   ACCESSMODES   STORAGECLASS   AGE
task-pv-claim   Bound     task-pv-volume   10Gi       RWO           manual         30s
```

### 4. Crie um Pod
O próximo passo é criar um Pod para usar o PersistentVolumeClaim como um volume.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: task-pv-pod
spec:
  volumes:
    - name: task-pv-storage
      persistentVolumeClaim:
        claimName: task-pv-claim
  containers:
    - name: task-pv-container
      image: nginx
      ports:
        - containerPort: 80
          name: "http-server"
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: task-pv-storage
```

Verifique se o contêiner no Pod está em execução:
```bash
kubectl get pod task-pv-pod
```

Obtenha um shell para o contêiner em execução em seu Pod:
```bash
kubectl exec -it task-pv-pod -- /bin/bash
```

No Shell do Pod verifique se o servidor Nginx está servindo o arquivo index.html do caminho definido pelo volume hostPath.
```bash
apt update
apt install curl
curl http://localhost/
```

A saída deve ser o conteúdo do arquivo index.html do hostPath.
```bash
 Hello Kubernetes Storage
 ```

 ### 5. Delete o Pod
 Exlua o Pod, o VolumePersistentClaim e o VolumePersistent para limpar o laboratório

 ```bash
kubectl delete pod task-pv-pod
kubectl delete pvc task-pv-claim 
kubectl delete pv task-pv-volume
```
