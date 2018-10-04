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

## Example 2 (Author)
...
## Example N (Author)
...