### Description

The following contains a log of the dates when a downtime of the WFAU TAP services occured. 
The symptom of the downtime is consistent, in that the VM no longer accepts incoming connections, either via ssh or HTTP. Any requests to the TAP endpoints return a 503. A fix requires restarting the VM and re-running the TAP import process

### Dates

* 29/04/2021
* 18/05/2021
* * All Nodes (FT, Proxy & Healthchecker) on trop02 had a paused status. Destroy / Start did not recover any of them this time. Had to recreate

