* Pre-req's
  * Configure the Docker daemon, in particular to use systemd for the management of the container’s cgroups
    ```
    sudo mkdir /etc/docker
    cat <<EOF | sudo tee /etc/docker/daemon.json
    {
      "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "100m"
      },
      "storage-driver": "overlay2"
    }
    EOF
    ```
  * Check and switch off swap
    ```
    swapon -s
    Filename        Type    Size  Used  Priority
    /dev/dm-1                               partition 1003516 1036  -2
    sudo swapoff /dev/dm-1
    swapon -s
    ```
  * Switch off swap in fstab. Comment the line in fstab which is meant for swap. `#/swap.img  none  swap  sw  0 0`

