# WFAU TAP Services
The following contains information for the currently deployed WFAU TAP Services


# OSA

URL: http://tap.roe.ac.uk/osa

## Databases

* ATLASDR1
* ATLASDR2
* ATLASDR3
* ATLASDR4
* 2MASS
* 2XMM
* WISE
* VIKINGDR3
* VHSDR1
* MGC
* GLIMPSE
* FIRST
* DENIS
* VPHASDR3
* VVVDR4
* SDSSDR7
* SDSSDR9

# VSA

URL: http://tap.roe.ac.uk/vsa

## Databases

* VVVDR1
* VVVDR2
* VVVDR4
* VHSDR1
* VHSDR2
* VHSDR3
* VHSDR6
* VMCDR1
* VMCDR2
* VMCDR3
* VMCDR4
* VIKINGDR2
* VIKINGDR3
* VIKINGDR4
* VIDEODR2
* VIDEODR3
* VIDEODR4
* VIDEODR5
* UKIDSSDR4PLUS
* UKIDSSDR5PLUS
* UKIDSSDR6PLUS
* UKIDSSDR7PLUS
* UKIDSSDR8PLUS
* UKIDSSDR9PLUS
* UKIDSSDR10PLUS
* SDSSDR1
* SDSSDR3
* SDSSDR5
* SDSSDR7
* SDSSDR8
* SDSSDR9
* 2MASS
* ROSAT
* FIRST
* IRAS
* SSA
* GLIMPSE
* 2XMM
* MGC
* Stripe82
* WISE



# WSA

URL: http://tap.roe.ac.uk/wsa

## Databases

* UKIDSSDR1PLUS
* UKIDSSDR2PLUS
* UKIDSSDR3PLUS
* UKIDSSDR4PLUS
* UKIDSSDR5PLUS
* UKIDSSDR6PLUS
* UKIDSSDR7PLUS
* UKIDSSDR8PLUS
* UKIDSSDR9PLUS
* UKIDSSDR10PLUS
* UKIDSSDR11PLUS
* SDSSDR1
* SDSSDR3
* SDSSDR5
* SDSSDR7
* SDSSDR8
* SDSSDR9
* 2MASS
* ROSAT
* FIRST
* IRAS
* SSA
* GLIMPSE
* 2XMM
* MGC
* Stripe82
* WISE
* WFCAMCAL08B



# SSA
Description:

URL: http://tap.roe.ac.uk/ssa

## Databases

* SSA
* 2MASS
* 2MPZ
* WISExSCOSPZ
* SDSSDR1
* SDSSDR5
* SDSSDR7
* SDSSDR8
* SDSSDR9
* 6dF


***

# Usage example

The following shows an example of how to query the WFAU TAP services using the pyvo package

pyvo: https://pyvo.readthedocs.io/en/latest/

## Using an Synchronous Query

`result = pyvo.dal.TAPService(access_url).run_sync(query)`

## Using an Asynchronous Query
```
import pyvo
access_url="http://tap.roe.ac.uk/ssa"
query="SELECT COUNT(*) FROM SSA.Plate"
job = pyvo.dal.TAPService(access_url).submit_job(query)
job.run()
while job.phase == 'EXECUTING':
    time.sleep(2)

resultsAS = job.fetch_result()
print(resultsAS)
```