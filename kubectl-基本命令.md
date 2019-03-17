物料
一个简单的 yml(yaml) 文件 pod_nginx.yml
``` file
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
      - containerPort: 80
```
## pod 的增、删、查

```sh
# 创建一个pod
kubectl create -f pod_nginx.yml
# 删除一个pod
kubectl delete -f pod-nginx.yml
# 获取所有pod
kubectl get pods -o wide

# 获取一个pod 的详细信息
kubectl describe pods nginx

```
## 进入pod 的container
```
kubectl exec -it nginx sh
kubectl exec -it nginx -c <$containid>

```
## 端口映射
```
kubectl port-forward nginx 8080:80
```

## 扩展

```
# 设置名字为nginx 的pod的 replicas为2 
kubectl scale rs nginx --replicas=2

```