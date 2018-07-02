Quota can be set on the directories on a GlusterFS volume. An example playbook looks like:

```
---
- hosts: ganesha_master
  remote_user: root
  gather_facts: no
  tasks:
    - gluster_volume:
         state: present
         name: ganeshavol
         directory: /foo
         quota: 100MB

```

To set quota on a sub-directory:

```
---
- hosts: ganesha_master
  remote_user: root
  gather_facts: no
  tasks:
    - gluster_volume:
         state: present
         name: ganeshavol
         directory: /bar/bing
         quota: 500MB
```
