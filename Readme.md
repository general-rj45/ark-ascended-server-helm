1. Создаем PVC
2. Создаем неймспейс 

```
kubectl create ns asa
```
3. Создаем пвс (эти пвс кастомные, нужно себе создавать иначе)
```
kubectl apply -n asa -f pv-pvc.yaml
```

4. Запускаем хелм 

```
helm upgrade --install asa helm-chart -n asa
```

Образ взятый за основу - https://hub.docker.com/r/acekorneya/asa_server