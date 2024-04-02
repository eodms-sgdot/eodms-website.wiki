### Overview

The procedure is aimed at vendors or partner agencies who wish to deliver EO imagery to EODMS for cataloging, archival, and access. One of SFTp or S3 delivery is supported.

### SFTP Procedure

1. Send your *public* SSH RSA key to eodms-sgdot@nrcan-rncan.gc.ca and an operator will provision your SFTP account. 
- If you do not already have a public/private key pair, you may generate one per, https://docs.aws.amazon.com/transfer/latest/userguide/key-management.html. 
2. Once received, and an account is provisioned, an EODMS administrator will reach out to perform a test connection. 
- On Windows, we recommend using FileZilla 

  ![image](https://github.com/eodms-sgdot/eodms-website/assets/103065262/61fe2f3a-9574-46d9-994c-10554c6163e1)
- On Linux you may use Open SSH

### S3 Procedure (Coming Soon)

### Delivery Procedure

1. Each provider account is provisioned by EODMS to have restricted write access to their provider directory e.g. `s3://eodms-dds-prod/FTPROOT/nmso/<provider>/`.
2. Inside the provider directory, the `<recipient>/<satellite>/<sensor>/` directory convention must be used. For example, if the provider digital globe wishes to deliver WorldView-3 products to the Government of Canada's Department of Natural Resources Canada, then products should be copied to `s3://eodms-dds-prod/FTPROOT/nmso/dglobe/nrcan/w2/w2`, where `nrcan` abbreviation can be found from https://www.canada.ca/en/government/dept.html. The `w2` satellite/sensor abbreviation is agreed upon between EODMS and the provider ahead of time.

If a provider has any questions on these procedures, please do not hesitate to email eodms-sgdot@nrcan-rncan.gc.ca.
