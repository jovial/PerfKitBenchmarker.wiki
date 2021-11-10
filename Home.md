## Installing

```
laptop$ git clone https://github.com/jovial/PerfKitBenchmarker
laptop$ PerfKitBenchmarker/
laptop$ git checkout fix/openstack
# This will download the dependencies for the intel HPL run
laptop$ ./deps.sh
laptop$ python3 -m venv ~/venv-perfkit
laptop$ source ~/venv-perfkit/bin/activate
(venv-perfkit) laptop$ pip install -U pip
(venv-perfkit) laptop$ pip install -r requirements.txt
# MAC OS only
(venv-perfkit) laptop$ pip install gnureadline
(venv-perfkit) laptop$ pip install -r perfkitbenchmarker/providers/openstack/requirements.txt  
```

## Benchmark configuration

The benchmark configuration is contained within the `openstack.conf` configuration file. This list of benchmarks that will be run is configured with the benchmarks variable:

```
benchmarks:
  - iperf: *iperf_udp
  - iperf: * iperf_tcp
  - fio: *fio
  # Seems to require a secondary disk (ephemeral storage)
  - fio: *fio_local
  #- unixbench: *unixbench
  #- hpcc: *hpcc
  # NOTE: you need to run deps.sh for this to work
  - hpcc: *intel_hpl
  #- cluster_boot: *cluster_boot
  #- redis_memtier: *redis_memtier
  # Disabled as fails to start cluster.
  #- cassandra_stress: *cassandra_stress
```

### OpenStack configuration for the benchmarking

General requirements:

- fio_local: requires an ephemeral disk


```
+
+# Ubuntu with optimizations
+# NOTE(wszumski): Someone has uploaded a version with out these set. Delete that version?
+scp_image_ubuntu_benchmarking_2021_10_26:
+  name: "benchmark.Ubuntu-20.04.2021-10-26"
+  # Image not kept indefinitely
+  image_url: "https://cloud-images.ubuntu.com/focal/20211026/focal-server-cloudimg-amd64.img"
+  properties:
+    hw_disk_bus: "scsi"
+    hw_scsi_model: "virtio-scsi"
+    hw_vif_model: "virtio"
+    hw_vif_multiqueue_enabled: "true"
+    os_distro: "ubuntu"
+    os_type: "linux"
+    os_version: "20.04"
```

The changes were reverted after the benchmarks had been run.

## Running the benchmarks

```
./pkb.py --cloud OpenStack --os_type ubuntu2004 --image benchmark.Ubuntu-20.04.2021-10-26 --openstack_network internal --openstack_floating_ip_pool external --ssh_control_path=/tmp/perfkit-%h‐%r --http_proxy=<proxy> --https_proxy=<proxy> --no_proxy localhost --benchmark_config_file openstack.conf
```
