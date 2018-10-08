The goal of this wiki page is to collect examples to find out which information we need in our descriptors to support CNFs (Kubernets-based).

We aim to follow a very pragmatic approach here, so we (the SDK/schema guys, specifically Manuel/Stefan) are asking for examples of informations, configurations, descriptors that are used to deploy a CNF (or any other application) on Kubernets. Based on the collected information we plan to prepare a first draft of 5GTANGO descriptors with CNF support.

You should ask the question: **"What do I need to tell the 5GTANGO SP, to be able to deploy my CNF?"**

This is the kind of information we need to update the descriptor models.

(please just put your informal contributions into this page, we will then process and consolidate it)

---

## Example 1 (Manuel)

According to K8s [docu](https://kubernetes.io/docs/concepts/services-networking/service/), a K8s service is described as follows:

```
kind: Service
apiVersion: v1
metadata:
  name: my-service
spec:
  selector:
    app: MyApp
  ports:
  - protocol: TCP
    port: 80
    targetPort: 9376
```

### Field(s) of interest for our CNF-enabled VNFDs:

* `app` -> how does this map to Containerimages to be used?
* `prots` (and subsections)

## Example 2 (Felipe)
Simplest case 1 POD 1 container no replicas, 1 port exposed

This is the most basic deployment in kubernetes triggered by the command: `kubectl run nginx --image nginx --expose --port 80`. Note that we only pass the name of the deployment, the name of the image and the port that we want to expose.

```yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
  creationTimestamp: 2018-10-07T14:41:22Z
  generation: 1
  labels:
    run: nginx
  name: nginx
  namespace: default
  resourceVersion: "2014536"
  selfLink: /apis/extensions/v1beta1/namespaces/default/deployments/nginx
  uid: 0f6b225c-ca3f-11e8-9b53-fa163e45ea1b
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      run: nginx
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        run: nginx
    spec:
      containers:
      - image: nginx
        imagePullPolicy: Always
        name: nginx
        ports:
        - containerPort: 80
          protocol: TCP
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
status:
  availableReplicas: 1
  conditions:
  - lastTransitionTime: 2018-10-07T14:41:46Z
    lastUpdateTime: 2018-10-07T14:41:46Z
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: 2018-10-07T14:41:22Z
    lastUpdateTime: 2018-10-07T14:41:46Z
    message: ReplicaSet "nginx-6f858d4d45" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 1
  readyReplicas: 1
  replicas: 1
  updatedReplicas: 1
```

Service:
```yaml
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: 2018-10-07T14:41:23Z
  name: nginx
  namespace: default
  resourceVersion: "2014485"
  selfLink: /api/v1/namespaces/default/services/nginx
  uid: 0fd5845a-ca3f-11e8-9b53-fa163e45ea1b
spec:
  clusterIP: 10.100.201.131
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    run: nginx
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
```

Notes:
* In this example, the developer only provides the name of the service, image name and ports to be exposed.
* The port required by the developer is only exposed internally to the cluster. 
* The mapping between the `service` (Networking part) and the `deployment` (Containers) to indicate where to send the traffic is made by the labels in service.spec.selector and deployment.spec.template.metadata.labels

## Example 3 (Felipe)
Limiting the CPU and memory and storage of the PODs in the cluster. Based on [k8s docu](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/) we can define the container with the following information:

In this example, the POD will have 2 containers (database and WordPress) Each one limited in CPU, memory and storage.

```yaml
spec:
  containers:
  - name: db
    image: mysql
    env:
    - name: MYSQL_ROOT_PASSWORD
      value: "password"
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
        ephemeral-storage: "2Gi"
      limits:
        memory: "128Mi"
        cpu: "500m"
        ephemeral-storage: "4Gi"
  - name: wp
    image: wordpress
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
        ephemeral-storage: "1Gi"
      limits:
        memory: "128Mi"
        cpu: "500m"
        ephemeral-storage: "3Gi"
```

## Example 4 (Felipe)
Adding Liveness and Readiness Probes to the POD

Liveness probe via file
```yaml
spec:
  containers:
  - name: liveness
    image: k8s.gcr.io/busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -rf /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
```

Liveness probe via HTTP:
```yaml
spec:
  containers:
  - name: liveness
    image: k8s.gcr.io/liveness
    args:
    - /server
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
        httpHeaders:
        - name: X-Custom-Header
          value: Awesome
      initialDelaySeconds: 3
      periodSeconds: 3
```

Liveness probe via socket
```yaml
spec:
  containers:
  - name: goproxy
    image: k8s.gcr.io/goproxy:0.1
    ports:
    - containerPort: 8080
    readinessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 10
    livenessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 20
```

For readiness is similar than liveness. The advantage of readiness is to not include in the load balancer of the service the pod to not send traffic when it is not available:

```yaml
readinessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```
## Example 5 (Felipe)
Include configuration / licenses files (Templates that can be rendered by FSM or configuration files directly) or variables / secrets (Passed by the orchestrator)

We have several ways to mount a config 

Usage of files from [kubernetes docu](https://kubernetes.io/docs/tutorials/configuration/) configuring a redis container

We have the data file called redis-config
```yaml
apiVersion: v1
data:
  redis-config: |
    maxmemory 2mb
    maxmemory-policy allkeys-lru
kind: ConfigMap
metadata:
  name: example-redis-config
```

Linking to the container:
```yaml
spec:
  containers:
  - name: redis
    image: kubernetes/redis:v1
    env:
    - name: MASTER
      value: "true"
    ports:
    - containerPort: 6379
    resources:
      limits:
        cpu: "0.1"
    volumeMounts:
    - mountPath: /redis-master-data
      name: data
    - mountPath: /redis-master
      name: config
  volumes:
    - name: data
      emptyDir: {}
    - name: config
      configMap:
        name: example-redis-config
        items:
        - key: redis-config
          path: redis.conf
```

Usage of variables, from [kubernetes docu](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#define-container-environment-variables-using-configmap-data) to configure the service inside the container. 

The following config map will have 2 environment variables

```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: special-config
     namespace: default
   data:
     SPECIAL_LEVEL: very
     SPECIAL_TYPE: charm
```
To use all environment variables then the deployment should have:

```yaml
   spec:
     containers:
       - name: test-container
         image: k8s.gcr.io/busybox
         command: [ "/bin/sh", "-c", "env" ]
         envFrom:
         - configMapRef:
             name: special-config
```

or to specify directly wich environment variable is going to be used then:

```yaml
spec:
  containers:
    - name: test-container
      image: k8s.gcr.io/busybox
      command: [ "/bin/sh", "-c", "echo $(SPECIAL_LEVEL_KEY) $(SPECIAL_TYPE_KEY)" ]
      env:
        - name: SPECIAL_LEVEL_KEY
          valueFrom:
            configMapKeyRef:
              name: special-config
              key: SPECIAL_LEVEL
        - name: SPECIAL_TYPE_KEY
          valueFrom:
            configMapKeyRef:
              name: special-config
              key: SPECIAL_TYPE
```

Secrets from [kubernetes docu](https://kubernetes.io/docs/concepts/configuration/secret/) can be configured like:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
data:
  username: YWRtaW4=
  password: MWYyZDFlMmU2N2Rm
type: Opaque
```

where real username and password are hidden using base64 algorithm like:

```bash
$ echo -n 'admin' | base64
YWRtaW4=
$ echo -n '1f2d1e2e67df' | base64
MWYyZDFlMmU2N2Rm
```
`[José] Just a note here: we should find a better way of scripting user names and passwords, since Base64 is bi-directional and allows for the decoding of them... do you agree?`
Yes, I agree. base64 encode is the same as plaintext. [Kubernetes docu](https://kubernetes.io/docs/concepts/configuration/secret/#security-properties)

It is linked to the container via:
```yaml
spec:
  containers:
  - name: mypod
    image: redis
    volumeMounts:
    - name: foo
      mountPath: "/etc/foo"
      readOnly: true
  volumes:
  - name: foo
    secret:
      secretName: mysecret
```

## Example N (Author)
...