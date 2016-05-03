Hiera Configuration
===================

A generic configuration is defined in ``puppet-hpc/hieradata/common.yaml", in your own hiera files you could just redefine, the following values:

~~~
slurm_primary_server:         "%{hiera('cluster_prefix')}%{::my_jobsched_server}1"
slurm_secondary_server:       "%{hiera('cluster_prefix')}%{::my_jobsched_server}2"

slurmcommons::partitions_conf:
  - "Nodename=%{hiera('cluster_prefix')}cn01 CPUs=4 RealMemory=512 State=UNKNOWN"
  - "PartitionName=cn Nodes=%{hiera('cluster_prefix')}cn01 Default=YES MaxTime=INFINITE State=UP"

~~~