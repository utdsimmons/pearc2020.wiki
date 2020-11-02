## Cloudbank Reference Cluster

The goal of this mentorship project is to take the [cloudformation](https://aws.amazon.com/cloudformation/) + [packer](https://packer.io) infrastructure developed by [Chris Downing](mailto:chrdowni@amazon.co.uk),
that was modified and presented for PEARC20, and turn it into a reference implementation for deploying an AWS OHPC elastic cluster.

As given at PEARC20, the infrastructure that was developed and presented is a teaching infrastructure. 
It tries to re-implement a bare metal style cluster directly in AWS and several design decisions were made to make it suitable for education.
However, those same design decisions make it unsuitable for production.

By the end of this project, we aim to have a complete reference implementation for running OHPC at AWS suitable for use with [Cloudbank](https://www.cloudbank.org/) resources.

### Milestone 1 (Due 11/06/2020)

* Documentation of OHPC 2.0 + CentOS 8.2 test cluster using virtualbox
* Documentation of setting up EventEngine + a CentOS 8.2 EC2 instances with packer and deployment of an elastic cluster
  * Simple cluster like Exercise 1 (no x2go and no open ondemand) but elastic like Exercise 3
  * Contact [Chris Downing](mailto:chrdowni@amazon.co.uk) via email or slack to get an EventEngine hash

### Milestone 2 (Due 12/15/2020)

* Document minimal IAM permissions needed to build the AMIs and deploy the CF template
* Complete reference production implementation for running an elastic OHPC 2.0 cluster at AWS with:
  * CentOS 8.2 with both x86_64 and ARM
  * Self-contained deployment using S3 buckets to transfer files to the cluster instead of hardcoded gist links from tutorial
  * Directory services via LDAP and/or configuration management for syncing /etc/passwd|group|shadow
  * EFS /home directories for all users with quotas (document how backups work)
  * Ability to redeploy with new master / login nodes but IAM and storage is preserved
  * Other features as time permits
    * GPU support
    * Fleet provisioning / spot price integration
* Initial documentation and possible future work recommendations

