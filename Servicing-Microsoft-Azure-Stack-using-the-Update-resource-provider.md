Update Microsoft Azure Stack using the Update resource provider #AzureStackUpdate [1.0.170828.1]

Goal:
Azure Stack operators are faced with the enormous challenge of keeping their solution both secure and functional. They must ensure the solution is not vulnerable to threats, external or internal—while maintaining negotiated service level agreements.

Challenge:
Operators must be able to safely and reliably update their Azure Stack infrastructure from a “single source” while providing highly-available, mission critical services to their customers. Updates can range in scope from software to hardware—across core components of the system. Microsoft must provide customers with the ability to update any aspect of their infrastructure while ensuring that business applications, services and workloads are highly available. Updates, as well as the update process must be easy, single-sourced and released on a predictable cadence. This allows customers to focus on other aspects of their business.

Solution:
Microsoft has built the Update resource provider, native to a multi-node Azure Stack deployment.  Managing updates from the administrator portal is a simple process. Operators navigate to the Updates tile to:

•	view important information such as the current stamp version.

•	install updates.

•	review update history for previously installed updates. 


As updates are installed, an operator can easily view high-level status as the update process iterates through various subsystems in Azure Stack. Example subsystems include physical hosts, service fabric, infrastructure virtual machines, and services that provide both the administrator and user portals.

Plan for updates:
Starting at general availability, Microsoft will release update packages that contain both security and non-security related payload. It is important that customers keep their stamps current to maintain both security and functional environments. 

It is also important to note that maintenance operations may affect tenant workloads. We strongly recommend that you notify users of the maintenance operation and that you schedule normal maintenance windows during non-business hours as much as possible during the entire update process.

You can keep up with the most current information on updating Azure Stack by visiting the following site, http://aka.ms/azurestackupdate. 

How to import and install updates:
The following procedure shows how to import and install updates as an Azure Stack operator.

1.	Download the update package from Microsoft and review the contents. An update pacakge will typically consist of a single self-extracting executable (.exe), corresponding bin files (.bin) and a single metadata (.xml) file.  
 
•	The package.exe file contains the payload for the update, for example the latest cumulative update for Windows Server.  

•	The corresponding package.bin file(s) provide compression for the payload as associated with the executable.

•	The metadata.xml file contains essential information about the update, for example the publisher, name, prerequisite, size and support path URL. 


2.	To import the update package to Azure Stack, in the administrator portal, under Data + Storage, click Storage Accounts.
 
3.	In the filter box, type update, and select the updateadminaccount.
 
4.	In the updateadminaccount storage account details, under Services, select Blobs.
 
5.	On the Blob service tile, click + Container to create a new container, give it a name (for example update-1709), and then click OK.
 
 
6.	After the container is created, click Upload to upload the package.exe, any associated .bin files, and the metadata.xml files into the container. 


7.	Browse to the package.exe file, and then click Open in the file explorer window.  Next, click Upload in the administrator portal.


8.	Do the same for the package.bin and metadata.xml files.
 
 
9.	When done, you can review the Notifications. A notification should indicate that upload has completed.
Navigate back to the Update tile to review the newly-added update package.
 
10.	To install an update, select the package marked as Ready and either right-click and select Update now, or click Update now in the command bar at the top of the window.
 
How to review updates:
You can drill into the Update tile to view information about updates that may have already been imported, or updates you plan to install on a certain date. 

After an update package is uploaded to Azure Stack, the top-level Update tile will indicate that an update is available, and show the current version of the stamp.

KNOWN ISSUES:  
1.  After the update has completed successfully (23 steps), the UI may not reflect the updated version and will express an update is available.  We will address this issue in future builds [13330284].  Use the "Installed updates" filter to review information about previous runs.