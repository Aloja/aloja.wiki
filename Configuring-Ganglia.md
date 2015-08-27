## Gmond

Each node that we want to monitor with Ganglia has to run the Ganglia monitoring daemon (aka gmond).

Since _multicast_, Ganglia's preferred way to exchange data, is not always supported, one node is chosen as the gmond "receiver" (normally the cluster's main node, eg node -00), and all nodes are configured to send to this node. This allows to use the same configuration file on all the cluster nodes, including the receiver node itself.

The receiver node is thus the only one that knows the status of the entire cluster, so this is the node to which gmetad, Ganglia's meta collector daemon, needs to connect to receive the cluster data (see below for details about gmetad). In the following, we assume that gmond receiver node is node -00 in a cluster (eg, **al-73-00** for cluster **al-73**).

To install gmond on a node, include the following in the cluster or node configuration:

    extraLocalCommands="
    ...
    install_ganglia_gmond;
    config_ganglia_gmond $clusterName;
    ..."

_**$clusterName**_ is the value that ends up in gmond's config file (/etc/ganglia/gmond.conf):

    cluster {
      name = "al-73"    /* this one */

Normally it will be the real cluster name, in special cases (eg standalone nodes) you may want to change it to something appropriate.

## Gmetad

Gmond listens for incoming TCP connections (ie, from gmetad) on TCP port 8649 be default, and we should arrange for this port to be reachable by gmetad. Usually this is achieved using an SSH tunnel, directly against node -00's public IP if available, or against the appropriate forwarded port of the cluster's public IP. If gmetad is in the same internal network as gmond, no tunnel is necessary (see examples below).

....

## Ganglia web interface

This needs to be installed on a machine with a running gmetad, and will show all the clusters that gmetad knows about. No configuration is necessary, just install it with

    extraLocalCommands="
    vm_install_webserver;
    ...
    install_ganglia_web;
    ..."

And go to **`http://webserver_ip_or_address/ganglia/`** to access it.