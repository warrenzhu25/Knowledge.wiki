1. How to install YuniKorn on K8s?

```
helm repo add yunikorn  https://apache.github.io/incubator-yunikorn-release
helm repo update
kubectl create namespace yunikorn
helm install yunikorn yunikorn/yunikorn --namespace yunikorn
```
http://yunikorn.apache.org/docs/next/#install

2. How to update cluster config such adding new queues?
```
kubectl edit cm yunikorn-configs -n yunikorn
```
Sample content
```
partitions:
- name: default
  queues:
  - name: root
    parent: true
    submitacl: '*'
    queues:
      - name: advertisement
      - name: search

```

http://yunikorn.apache.org/docs/next/design/scheduler_configuration

3. How to map YuniKorn queue to k8s namespace?
This is controlled by placement rules as below:
```
  placementrules:
  - name: tag
    create: true
    value: namespace
```
http://yunikorn.apache.org/docs/next/user_guide/placement_rules#tag-rule

4. How to access web UI?
```
kubectl port-forward svc/yunikorn-service 9889:9889 -n yunikorn
```
Then open `http://localhost:9889` in web browser

http://yunikorn.apache.org/docs/next/#access-the-web-ui

5. How to control spark app using which scheduler?
Disable adminssion controller
```
kubectl scale --replicas=0 deploy yunikorn-admission-controller -n yunikorn

```
If we to use yunikorn scheduler, set scheduler explicitly in pod template as below:
```
spec:
  schedulerName: yunikorn
```
http://yunikorn.apache.org/docs/next/user_guide/workloads/run_spark
