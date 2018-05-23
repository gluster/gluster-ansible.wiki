## Overview

Before a GlusterFS volume is created it is necessary to create a Trusted Storage Pool. A Trusted Storage Pool is a  network of storage servers which will be part of a GlusterFS volume. New node(s) can be added to a GlusterFS volume only if they are part of a Trusted Storage Pool. This module allows user to add/delete nodes from a Trusted Storage Pool.

## Synopsis

Create, add or delete nodes to/from a Trusted Storage Pool 

## Requirements

* GlusterFS >= 4.0

## Parameters

| Parameter                     |Choices| Default value         | Comments                          |
|--------------------------|-------|-----------------------|-----------------------------------|
| state |  | present/absent   | present  | Whether to probe or detach the list of peers |
| nodes    |  |    | List of nodes that form the trusted storage pool. Can also provide comma separated list of hosts. Refer examples. |
| force  | yes/no/true/false | no | Force the peer detach. |

## Examples

```
- name: Create a trusted storage pool
  gluster_pool:
        state: present
        nodes:
             - 10.0.1.5
             - 10.0.1.10
```

```
- name: Create a trusted storage pool
  gluster_pool:
        state: present
        nodes: 10.0.0.1,10.0.1.2,10.0.1.3,10.0.1.4
```


```
- name: Delete a node from the trusted storage pool
  gluster_pool:
         state: absent
         nodes:
              - 10.0.1.10
```

```
- name: Delete a node from the trusted storage pool by force
  gluster_pool:
         state: absent
         nodes:
              - 10.0.0.1
         force: true
```

