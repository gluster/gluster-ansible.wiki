The release of GlusterD2 with GlusterFS 4.0 changes the way we create/modify/delete GlusterFS clusters. GlusterD2 provides REST API for GlusterFS cluster manipulation.

We have three new Ansible modules to deploy GlusterFS clusters:

* [glusterfs_peer](glusterfs_peer)
* [glusterfs_volume](glusterfs_volume)
* [glusterfs_georep](glusterfs_georep)

These modules will be communicating with the GlusterFS clusters using the REST API.
