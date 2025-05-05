# Overview

The procedure is aimed at vendors or partner agencies who wish to deliver EO imagery to EODMS for cataloging, archival, and access. One of SFTp or S3 delivery is supported.

# S3 Procedure

Required: Provider's AWS account number and ideally, role that they will use to connect.
 
EODMS side:
- Create specific role for the provider account 
- Grant role access to bucket (restricted by prefix)

Provider side:
- Assume role created, above.
- Access bucket, and delivery imagery

# SFTP Procedure

1. Send your *public* SSH RSA key to [eodms-sgdot@nrcan-rncan.gc.ca](mailto:eodms-sgdot@nrcan-rncan.gc.ca) and an operator will provision your SFTP account. 
- If you do not already have a public/private key pair, you may generate one per, https://docs.aws.amazon.com/transfer/latest/userguide/key-management.html. 
2. Once received, an operator will provision an SFTP account, and will reach out to perform a test connection. 
- On Windows, we recommend using FileZilla 

  ![image](https://github.com/eodms-sgdot/eodms-website/assets/103065262/61fe2f3a-9574-46d9-994c-10554c6163e1)
- On Linux you may use Open SSH

# Delivery Procedure

1. Each provider account is provisioned by EODMS to have restricted write access to their provider directory, `s3://eodms-dds-prod/FTPROOT/nmso/<provider>/` or `sftp://sirs-sris.nrcan-rncan.gc.ca/FTPROOT/nmso/<provider>/`, depending on procedure followed above.
2. Inside the provider directory, the `/<recipient_gc-department>/<satellite>/<sensor>/` directory convention must be used. For example, if the provider digital globe wishes to deliver WorldView-3 products to Natural Resources Canada, then products should be copied to `s3://eodms-dds-prod/FTPROOT/nmso/dglobe/nrcan/w2/w2`, where `nrcan` abbreviation can be found from https://www.canada.ca/en/government/dept.html. The `w2/w2/` satellite-sensor abbreviation is agreed upon between EODMS and the provider ahead of time. The full list of previous agreed satellite-sensor conventions can be found in the [provider list](https://github.com/eodms-sgdot/eodms-website/wiki/NMSO4EO#providers).

If a provider has any questions on these procedures, please do not hesitate to email [eodms-sgdot@nrcan-rncan.gc.ca](mailto:eodms-sgdot@nrcan-rncan.gc.ca)
