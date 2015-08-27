Each node that you want to monitor with Ganglia has to run the Ganglia monitoring agent (aka gmond).

Since _multicast_, Ganglia's preferred way to exchange data, is not always supported, one node is chosen as the gmond "receiver" (normally the cluster's main node, eg node -00), and all nodes are configured to send to this node. This allows to use the same configuration file on all the cluster nodes, including the receiver node itself.

The receiver node is thus the only one that knows the status of the entire cluster, so this is the node to which gmetad, Ganglia's meta collector daemon, needs to connect to receive the cluster data (see below for details). In the following, we assume that gmond receiver node is node -00 in a cluster (eg, **al-73-00** for cluster **al-73**).