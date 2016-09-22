# Using the Updates Tile in Microsoft Azure Stack Technical Preview 2

1. Navigate to: \\su1fileserver\SU1_ManagementLibrary_1\CloudMedia\
2. Find the Config.xml file.
3  Create a copy of the Config.xml file in this same directory.
4. Rename the copied file to: CustomerConfig.xml.
5. Open the Azure Stack dashboard and select local under Region Management.
6. Scroll to the bottom to view the Current Version, Last Checked and State of the Updates tile.  
7. You can view the Update History as well by selecting an update from the Updates tile.
8. To install a new, available update, copy a sample update package for Azure Stack to the appropriate share.
9. In this case, use the provided package, for example, “MAS-2.0.0.0”.  See the Appendix section below for an example if needed.  If you were given a USB stick, use the copy in the Updates share.
10. Copy the sample update package to the following share: \\su1fileserver\SU1_ManagementLibrary_1\UpdatePackages.
11. Create the share \UpdatePackages on the file server as per above, or copy from the USB stick, if it does not exist.
12. After a few moments the portal will display the Available Update, in our example, “MAS Update 2.0.0.0” with a state of NotStarted, Version 2.0.0.0 and a package size of 10 (MB).
13. Select “MAS Update 2.0.0.0” and then click Update Now under Update Package.
14. The Portal will notify you that the update is running.
15. When finished, the portal will update the version and reflect the State as UpToDate if no applicable packages are available.
16. In addition, the fact that the update was successful can be seen in the Update History lens above.
17. Using our example, you can verify the update was successful by viewing the simple time stamp on the file created by Runupdate.ps1 from the MAS 2.0.0.0 package.