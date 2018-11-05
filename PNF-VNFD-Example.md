## VNFD with PDUs

This is an example of a VNFD which describes a PNF. It is a living document to define how such a descriptor should look like, so that we can create a schema for it. PNF and CNNF schemas are currently developed in [Issue 79](https://github.com/sonata-nfv/tng-schema/issues/79).


```yaml

---
descriptor_schema: "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/function-descriptor/vnfd-schema.yml"

vendor: "eu.5gtango"
name: "physical-test-vnf"
version: "0.9"
author: "5GTANGO Developer"
description: "A PNF example."


# virtual deployment units inside the VNF
physical_deployment_units:
  - id: "pdu01"

    # INPUTS NEEDED

    # Example: VNF contents
    #vm_image: "ubuntu:16.04"
    #vm_image_format: "docker" 
    #resource_requirements:
    #  cpu:
    #    vcpus: 1
    #  memory:
    #    size: 512
    #    size_unit: "MB"
    #  storage:
    #    size: 10
    #    size_unit: "GB"
    #connection_points:
    #  - id: "mgmt"
    #    interface: "ipv4"
    #    type: "internal"
    #  - id: "input"
    #    interface: "ipv4"
    #    type: "internal"
    #  - id: "output"
    #    interface: "ipv4"
    #    type: "internal"
        
        
# Manuel: This should not change, no?
connection_points:
  - id: "mgmt"
    interface: "ipv4"
    type: "management"
  - id: "input"
    interface: "ipv4"
    type: "external"
  - id: "output"
    interface: "ipv4"
    type: "external"
    

# This section should not change. Should be the same as a normal VNF.
virtual_links:
  - id: "mgmt"
    connectivity_type: "E-LAN"
    connection_points_reference:
      - "pdu01:mgmt"
      - "mgmt"
    dhcp: True
  - id: "input"
    connectivity_type: "E-Line"
    connection_points_reference:
      - "pdu01:input"
      - "input"
    dhcp: True
  - id: "output"
    connectivity_type: "E-Line"
    connection_points_reference:
      - "pdu01:output"
      - "output"
    dhcp: True

```

## ETSI IFA014

### 6.6 Information elements related to the PNFD



## ETSI SOL001

### 7.3 PNFD TOSCA Model


## ETSI SOL005

### 5.5.2.5 PnfdInfo
