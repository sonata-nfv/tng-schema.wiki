This is an example of a VNFD which describes a CNF. It is a living document to define how such a descriptor should look like, so that we can create a schema for it. It completes our [CNF examples](https://github.com/sonata-nfv/tng-schema/wiki/CNF-schema-model-input-collection).

```yaml

---
descriptor_schema: "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/function-descriptor/vnfd-schema.yml"

vendor: "eu.5gtango"
name: "cnf-nginx-vnf"
version: "0.1"
author: "Felipe Vincens and Manuel Peuster"
description: "Our first CNF VNFD for K8s deployment of an Nginx."


# Manuel: Have "cloudnative_deployment_units"
# instead of our normal "virtual_deployment_units"
cloudnative_deployment_units:
  - id: "cdu01"
    deployment:
        kind: Deployment
        # Manuel: Have the complete K8s "deployment" structure from example 2 here?
    service:
        kind: Service
        # Manuel: Have the complete K8s "service" structure from example 2 here?
 
connection_points:
# Manuel: Have a single connection point to the service endpoint? Unclear.
  - id: "input"
    interface: "ipv4"
    type: "serviceendpoint"
    

# Manuel Do we even need those?
virtual_links:
  # skipped for now, lets first focus on the deployment unit section
```