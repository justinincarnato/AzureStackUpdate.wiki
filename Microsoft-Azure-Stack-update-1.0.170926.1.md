## Getting started
As part of our ongoing commitment to performance, reliability and security, we sometimes need to perform maintenance operations on the Microsoft Azure Stack management infrastructure.  It is important to note that maintenance operations may impact both tenant workloads and portal operations.  Microsoft strongly recommends notifying users of the maintenance operation and recommend you schedule normal maintenance windows during non-business hours as much as possible.  Depending on workloads present on the system, we expect the update to take approximately two hours per physical host.

## Improvements and fixes
This is a test update to validate the Update resource provider.  Actual improvements and fixes will be provided in post-GA releases.

Key changes include:

 * *Will be populated in post-GA releases.*
 

## Known issues in this update
| Issue | Log message indicates: "Connecting to remote server HostName failed with the following error message : WinRM cannot complete the operation." Connecting to the specified host through the BMC shows that the host is stuck in a cycle of failed boot attempts|
|:------------|:---|
| Cause | A host can sometimes go into a bad state where it fails to boot from disk and sits in a failed boot loop, attempting to boot from PXE and fails (expected) forever. This prevents PNU from continuing on this host.|
| Resolution | Reboot the node via the BMC. After the node is back online, you can rerun the update. |

| Issue | Log message indicates: "Hyper-V encountered an error trying to access an object on computer 'HostName' because the object was not found. The object might have been deleted, or you might not have permission to perform the task." |
|:------------|:---|
| Cause | There is a known bug in this release of Windows where occasionally VMs go into a bad state which causes PowerShell operations on a particular host to fail. |
| Resolution | Identify the "bad" VMs using the following script on each host: <br><br>`$badvms = (gwmi -n root\virtualization\v2 msvm_computersystem \|` <br> `?{$_.caption -eq "Virtual Machine"} \|` <br> `?{$_.getrelated("msvm_virtualsystemsettingdata").count -eq 0})` <br> <br> That will get you any VMs that are in this bad state. This can be resolved by live-migrating these VMs using Failover Cluster Manager. The migration will cause their settings to be restored. After this you can rerun the update. |


| Issue | Log message indicates: "The remote server has been paused or is in the process of being started." |
|:------------|:---|
| Cause | This is a known issue with this build that is caused by a race condition between orchestration code bringing the host online and the cluster service initializing after host reboot. |
| Resolution | Rerun the update. |


## How to get this update
This update can be downloaded from -public endpoint- at GA.

## How to apply this update
Use the instructions provided in the email provided until Updates can be managed from the administrator portal.