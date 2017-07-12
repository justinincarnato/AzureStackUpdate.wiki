## Getting started
As part of our ongoing commitment to performance, reliability and security, we sometimes need to perform maintenance operations on the Microsoft Azure Stack management infrastructure.  These maintenance operations may impact tenant workloads.  Microsoft recommends notifying users of the maintenance operation and recommend you schedule normal maintenance windows during non-business hours as much as possible.  Depending on workloads present on the system, we expect the update to take N hours.

## Improvements and fixes
This update includes both security and quality improvements.  No new features are being introduced in this update.

Key changes include:
* A
* B
* C

## Known issues in this update
* Microsoft is not currently aware of any issues with this update.

## How to get this update
* This update can be downloaded from -public.endpoint-.

## How to apply this update
1. Logon to the Azure Stack Administration portal and navigate to _More services >_.
2. Under _Data + Storage_ select _Storage accounts_.
3. Under _Storage accounts_ select the _updateadminaccount_ under the _Name_ list.
4. Select _Overview_ then select _Blobs_ under _Services_.
5. Under _Blob service_, click _+ Container_.
6. Under _New container_, give the update package a _Name_, for example "update-1708".  For _Access type_ select _Container_ then click _OK_.
7. Select the newly created container and click _Upload_.
8. Under _Upload blob_, select the _browse_ folder under _Files_ and browse to the -package.zip- file, select _Open_, then _Upload_, leaving the default properties for both _Blob type_ and _Block size_.  Next, do the same for the corresponding -package.xml- file.