### Subscribe to RHSM and register to channels

To provision bare-metal hosts or VMs using gluster-ansible, use the role gluster.repositories and do a layered install. User is expected to have **username**, **password**, **pool-id** for the RHSM registration. Refer [gluster.repositories](https://github.com/sac/gluster-ansible-repositories).

Subscribe to RHSM and register to channels
```
---
- name: Subscribe to RHSM
  hosts: rhsm
  remote_user: root
  gather_facts: no

  vars:
    gluster_repos_username: qa@redhat.com
    gluster_repos_password: redhatqa
    gluster_repos_disable_all: true
    gluster_repos_pools: 8a85f9823e3d5e43013e3ddd4e9509c4
    gluster_repos_rhsmrepos:
       - rhel-7-server-rpms
       - rh-gluster-3-for-rhel-7-server-rpms
       - rh-gluster-3-nfs-for-rhel-7-server-rpms
  roles:
    - gluster.repos
```
Note: It is assumed that the VMs or the bare-metal hosts are installed with RHEL 7.x

