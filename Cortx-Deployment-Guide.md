# Auto Deploy - Provisioner CLI Commands for HW

`auto_deploy` CLI command will setup Salt, Provisioner and deploy all components on both nodes.

Salt configuration will have multi-master support to recover/replace a node, if failed. 

# Before You Start  

Checklist:
  - [ ]  Do you have the right Management VIP for the setup?  
  - [ ]  Do you have the right Cluster IP for the setup?  
  - [ ]  Do you have the IP address for public data network for each server (replace `enp175s0f0` with proper interface name): `ip a | grep inet | grep enp175s0f0 | egrep -v 'secondary|inet6'`? 
  - [ ]  Do you see the LUNs on the execution of this command: lsblk -S?  
  - [ ]  Do both the systems on your setup have valid hostnames, are the hostnames accessible: ping <hostname>?  
  - [ ]  Do you have a valid Username/Password for BMC on both server nodes? Have you tested them?  
  - [ ]  Do you have IPs for both storage controllers? (for inband these should be 10.0.0.2 & 10.0.0.3)?  
  - [ ]  Do you have the username and password for the controllers?  
  - [ ]  Have you checked if the controllers are accessible with the data that your have collected?  
  - [ ]  ssh <controller_username>@<controller_a_ip> (use controller password)  
  - [ ]  ssh <controller_username>@<controller_b_ip> (use controller password)  
  - [ ]  Have you setup In-band?  
  - [ ]  Have you disabled cross-connect using lsiutil?
  - [ ]  Are you reinstalling the existing setup? If so, have you applied a workaround to clean up the existing LVM metadata on the enclosure volumes ([method 1](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged), [method 2](https://github.com/Seagate/cortx-prvsnr/wiki/Alternative-method-for-removing-LVM-metadata-information-from-enclosure-volumes))?
  
# Steps: Auto Deploy:  

1.  Run cortx-prereqs script on both nodes

    `curl https://raw.githubusercontent.com/Seagate/cortx-prvsnr/cortx-1.0/cli/src/cortx-prereqs.sh -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr`

1.  If deploying on a HW setup with mellanox cards, check if the drivers are installed:  
    ```
    [root@sm27-r22 lsiutil]# rpm -qa|grep mlnx
        libibverbs-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        libmlx5-41mlnx1-OFED.4.7.0.3.3.47329.x86_64
        libmlx4-41mlnx1-OFED.4.7.3.0.3.47329.x86_64
        ibsim-0.7mlnx1-0.11.g85c342b.47329.x86_64
        mlnx-ofa_kernel-4.7-OFED.4.7.3.2.9.1.g457f064.rhel7u7.x86_64
        kmod-knem-1.1.3.90mlnx1-OFED.4.7.2.0.7.1.gec1f2f8.rhel7u7.x86_64
        kmod-kernel-mft-mlnx-4.13.3-1.rhel7u7.x86_64
        mlnx-fw-updater-4.7-3.2.9.0.x86_64
        dapl-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        libibverbs-devel-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        librxe-41mlnx1-OFED.4.4.2.4.6.47329.x86_64
        librxe-devel-static-41mlnx1-OFED.4.4.2.4.6.47329.x86_64
        librdmacm-devel-41mlnx1-OFED.4.7.3.0.6.47329.x86_64
        dapl-devel-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        libmlx5-devel-41mlnx1-OFED.4.7.0.3.3.47329.x86_64
        ibacm-41mlnx1-OFED.4.3.3.0.0.47329.x86_64
        libibverbs-devel-static-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        kmod-mlnx-ofa_kernel-4.7-OFED.4.7.3.2.9.1.g457f064.rhel7u7.x86_64
        mlnx-ofa_kernel-devel-4.7-OFED.4.7.3.2.9.1.g457f064.rhel7u7.x86_64
        knem-1.1.3.90mlnx1-OFED.4.7.2.0.7.1.gec1f2f8.rhel7u7.x86_64
        librdmacm-41mlnx1-OFED.4.7.3.0.6.47329.x86_64
        libibcm-41mlnx1-OFED.4.1.0.1.0.47329.x86_64
        libmlx4-devel-41mlnx1-OFED.4.7.3.0.3.47329.x86_64
        libibcm-devel-41mlnx1-OFED.4.1.0.1.0.47329.x86_64
        dapl-utils-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        librdmacm-utils-41mlnx1-OFED.4.7.3.0.6.47329.x86_64
        srptools-41mlnx1-5.47329.x86_64
        libibverbs-utils-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        mlnx-ethtool-5.1-1.47329.x86_64
        dapl-devel-static-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        mlnx-iproute2-5.2.0-1.47329.x86_64
        mlnx-ofed-all-4.7-3.2.9.0.rhel7.7.noarch
    ```

3. Install cortx-prvsnr:

   **Identify primary node and run below commands on primary node**
   
   ### Install cortx-prvsnr from local ISO

    i. Create directory to place ISO's
    ```
    $ mkdir -p /opt/isos; cd /opt/isos/
    ```
    ii.  Download latest version cortx-os ISO from http://cortx-storage.colo.seagate.com/releases/cortx_builds/custom-os-iso/
    ```
    $ E.g - curl -O http://cortx-storage.colo.seagate.com/releases/cortx_builds/custom-os-iso/cortx-os-1.0.0-8.iso 
    ```
    iii.  Download latest cortx ISO from http://cortx-storage.colo.seagate.com/releases/cortx_builds/centos-7.8.2003/<build-number>/iso/
    ```
    $ E.g - curl -O http://cortx-storage.colo.seagate.com/releases/cortx_builds/centos-7.8.2003/390/iso/cortx-1.0-390-single.iso 
    ```
    iv.  Download and execute cortx_prep.sh
    ```
    $ curl -O https://github.com/Seagate/cortx-prvsnr/blob/cortx-1.0/cli/src/cortx_prep.sh; chmod +x cortx_prep.sh; sh cortx_prep.sh
    ```

    ### OR   

    ### Install cortx-prvsnr from github
    i. Install git using yum
    ```
    yum install -y git
    yum install -y python3
    ```
    ii. Activate python virtual environment (Optional)
    ```
    python3 -m venv venv_cortx
    source venv_cortx/bin/activate
    ```    
    iii. Install provisioner api
    For latest main branch:
    ```
    pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@main#subdirectory=api/python 
    ```
    For latest cortx-1.0 branch:
    ```
    pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@cortx-1.0#subdirectory=api/python 
    ```
4.  Verify Provisioner installation(0.39.0 and above)
    ```
    $ provisioner --version
    ```
5.  Create config.ini file to root directory and update accordingly:
    
    **IMPORTANT NOTE: Please check every details in this file correctly according to your node.**  
    **Verify interface names are correct as per your node**  
    **Optional input** : `public_ip_addr ` remaining data from config.ini is mandatory.
   
    ```
    cd ~/
    vi ~/config.ini
    ```
    
    Sample config.ini
    ```
    [cluster]
    cluster_ip=172.19.222.12
    mgmt_vip=10.237.65.63



    [storage_enclosure]
    type=5U84
    controller.primary_mc.ip=10.237.66.68
    controller.secondary_mc.ip=10.237.65.123
    controller.user=manage
    controller.secret='!manage'
    controller.type=



    [srvnode-1]
    hostname=iu12-r22.pun.seagate.com
    network.mgmt_nw.iface=eno1
    network.data_nw.public_ip_addr=172.19.22.12
    network.data_nw.iface=enp24s0f0, enp24s0f1
    bmc.user=ADMIN
    bmc.secret='ADMIN1'



    [srvnode-2]
    hostname=iu10-r22.pun.seagate.com
    network.mgmt_nw.iface=eno1
    network.data_nw.public_ip_addr=172.19.22.10
    network.data_nw.iface=enp24s0f0, enp24s0f1
    bmc.secret='ADMIN1'
    bmc.user=ADMIN
    ```
6.  Run auto_deploy provisioner cli command 

    **NOTE:** This command will ask for nodes password during the initial cluster setup.

    ### If using remote hosted repos:
    ```
    provisioner auto_deploy --console-formatter full --logfile \
    --logfile-filename /var/log/seagate/provisioner/setup.log --source rpm \
    --config-path ~/config.ini --ha \
    --dist-type bundle \  
    --target-build '<path to base url for hosted repo>' \  
    srvnode-1:<fqdn:primary_hostname> \
    srvnode-2:<fqdn:secondary_hostname>
    ```
    **NOTE** : target-build should be link to base url for hosted repo OR Single ISO
    
    ### If using ISO(s): 

    Download ISO's if already not downloaded at /opt/isos:  
    ```  
    mkdir -p /opt/isos; cd /opt/isos
    wget <Cortx_pkgs_iso_link>  
    ``` 
    ```
    provisioner auto_deploy --console-formatter full --logfile \
    --logfile-filename /var/log/seagate/provisioner/setup.log --source iso \
    --config-path ~/config.ini --ha \
    --iso-cortx /opt/isos/cortx-1.0-<build_number>-single.iso \
    srvnode-1:<fqdn:primary_hostname> \
    srvnode-2:<fqdn:secondary_hostname>
    ```

    **Provide OS ISO if already downloaded at /opt/isos: `--iso-os /opt/isos/cortx-os-1.0.0-8.iso`**

7.  Once auto_deploy command is executed successfully, verify salt master setup on both nodes (setup verification checklist)
    ```
    salt '*' test.ping  
    salt "*" service.stop puppet
    salt "*" service.disable puppet
    salt '*' pillar.get release  
    salt '*' grains.get node_id  
    salt '*' grains.get cluster_id  
    salt '*' grains.get roles  
    ``` 
        
8.  Verify cortx cluster status:  
    ```
    pcs status
    ```

9. Get build details:
    ```
    provisioner get_release_version
    ```

# Deployment based on component groups:

If provisioner setup is completed and you want to deploy in stages based on component group

1. Deploy using component groups

   1. system component group
      ```
      provisioner deploy_dual --states system
      ```
   2. prereq component group
      ```
      provisioner deploy_dual --states prereq
      ```
   3. sync component group
      ```
      provisioner deploy_dual --states sync
      ```
   4. iopath component group
      ```
      provisioner deploy_dual --states iopath
      ```
   5. ha component group
      ```
      provisioner deploy_dual --states ha
      ```
   6. controlpath component group
      ```
      provisioner deploy_dual --states controlpath
      ```
   7. backup component group
      ```
      provisioner deploy_dual --states backup
      ```

## Known issues:  
1. Known Issue 19: [Known Issue 19: LVM issue - auto-deploy fails during provisioning of storage component (EOS-12289)](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged)