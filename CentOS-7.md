1. <a href="#front">CentOS 7</a>
  1. <a href="#front">Front-end node</a>
    1. <a href="#front-prerrequisites">Prerrequisites</a>
      1. <a href="#front-one">OpenNebula</a>
      1. <a href="#front-docker">Docker</a>
      1. <a href="#front-packages">Required packages</a>
    1. <a href="#front-install">Installation of ONEDock and activating it in ONE</a>
  1. <a href="#nodes">Computing nodes</a>
    1. <a href="#nodes-install">Installation of OpenNebula, Docker and the required packages</a>
      1. <a href="#nodes-one">OpenNebula</a>
      1. <a href="#nodes-docker">Docker</a>
      1. <a href="#nodes-packages">Required packages</a>
      1. <a href="#nodes-code">Full code for impatients</a>
    1. <a href="#nodes-onedock">Preparing ONE for ONEDock</a>

<a name="front" />
# Front-end node
<a name="front-prerrequisites" />
## Prerrequisites
<a name="front-one" />
### OpenNebula
You have to install OpenNebula (i.e. installing the opennebula-node package, the shared directories, the network bridge, etc.). That means that the OpenNebula node should be installed as if it was going to run KVM Virtual Machines. You can follow the instructions in the official [OpenNebula documentation](http://docs.opennebula.org/4.14/design_and_installation/quick_starts/qs_centos7_kvm.html).
<a name="front-docker" />
### Docker
Then you have to install Docker, according to the official [Docker documentation](https://docs.docker.com/engine/installation/linux/centos/).

You need to install a Docker Registry v2.0 that is usable from all the nodes. Its name must be included in the variable ```LOCAL_SERVER``` in the file ```/var/lib/one/remotes/onedock.conf```.

_REMEMBER_ to install the certificates of your Docker registry in the proper directories. The most easy way to install the certificate is to copy it into the folder ```/etc/docker/certs.d/$HOSTNAME:5000/```. But you should copy it for the whole system in case that you want to use other commands (e.g. curl).

For the case of CentOS 7, you can use a code like this:

```bash
mkdir -p /etc/docker/certs.d/$HOSTNAME:5000/
cp /var/lib/docker-registry/certs/domain.crt /etc/docker/certs.d/$HOSTNAME\:5000/
cp /var/lib/docker-registry/certs/domain.crt /etc/pki/tls/certs/
```
<a name="front-packages" />
### Required packages
Now install the required packages: jq, xmlstarlet

```bash
yum -y install jq xmlstarlet
```
<a name="front-install" />
## Installation of ONEDock and activating it in ONE

Once OpenNebula, Docker, a Docker Registry and the required packages have been installed, you can install ONEDock as follows (as root user):

```bash
cd /tmp/
git clone https://github.com/indigo-dc/onedock
cd onedock
./setup_files.sh
```

ONEDock will be installed. Then you should adjust the variables in ```/var/lib/one/remotes/onedock.conf``` according to your deployment. In particular:

* LOCAL_SERVER points to the local docker registry
* DATASTORE_DATA_PATH points to the folder in which the images in the docker registry are stored

In order to activate ONEDock in ONE, you just need to update the /etc/one/oned.conf file.

```bash
cat >> /etc/one/oned.conf << EOF
IM_MAD = [
      name       = "onedock",
      executable = "one_im_ssh",
      arguments  = "-r 3 -t 15 onedock" ]

VM_MAD = [
    name       = "onedock",
    executable = "one_vmm_exec",
    arguments  = "-t 15 -r 0 onedock",
    type       = "xml" ]

TM_MAD_CONF = [
    name = "onedock", ln_target = "SYSTEM", clone_target = "SYSTEM", shared = "yes"
]
EOF
```

Then you must add onedock to be available as transfer manager and datastore. Please locate the proper lines in /etc/one/oned.conf file and append the ```onedock``` keyword. In the default installation, the result will be similar to the next one:

```bash
TM_MAD = [
    executable = "one_tm",
    arguments = "-t 15 -d dummy,lvm,shared,fs_lvm,qcow2,ssh,vmfs,ceph,dev,onedock"
]

DATASTORE_MAD = [
    executable = "one_datastore",
    arguments  = "-t 15 -d dummy,fs,vmfs,lvm,ceph,dev,onedock"
]
```
<a name="nodes" />
# Computing nodes
<a name="nodes-install" />
## Installation of OpenNebula, Docker and the required packages
<a name="nodes-one" />
### OpenNebula
You have to install OpenNebula (i.e. installing the opennebula-node package, the shared directories, the network bridge, etc.). That means that the OpenNebula node should be installed as if it was going to run KVM Virtual Machines. You can follow the instructions in the official [OpenNebula documentation](http://docs.opennebula.org/4.14/design_and_installation/quick_starts/qs_centos7_kvm.html).
<a name="nodes-docker" />
### Docker
Then you have to install Docker, according to the [Docker documentation](https://docs.docker.com/engine/installation/linux/centos/).

_REMEMBER_ to install the certificates of your Docker registry in the proper directories. The most easy way to install the certificate is to copy it into the folder ```/etc/docker/certs.d/$HOSTNAME:5000/```. But you should copy it for the whole system in case that you want to use other commands (e.g. curl).

For the case of CentOS 7, you can use a code like this:

```bash
mkdir -p /etc/docker/certs.d/$HOSTNAME:5000/
cp /var/lib/docker-registry/certs/domain.crt /etc/docker/certs.d/$HOSTNAME\:5000/
cp /var/lib/docker-registry/certs/domain.crt /etc/pki/tls/certs/
```
<a name="nodes-packages" />
### Required packages
Now install the required packages: jq, xmlstarlet

```bash
yum -y install jq xmlstarlet
```

<a name="nodes-onedock" />
## Preparing ONE for ONEDock

You need to update the file ```/etc/sudoers.d/opennebula``` to add the file that will configure the network. You need to add the line

```bash
Cmnd_Alias ONEDOCK = /var/tmp/one/docker-manage-network, /usr/bin/qemu-nbd
```

And to activate this alias appending the alias in the following line

```bash
oneadmin ALL=(ALL) NOPASSWD: ONE_MISC, ONE_NET, ONE_LVM, ONE_ISCSI, ONE_OVS, ONE_XEN, ONEDOCK
```

Also you need to add the ```oneadmin``` user to the ```docker``` group, in order to be able to run docker containers.

```bash
usermod -aG docker oneadmin
```
