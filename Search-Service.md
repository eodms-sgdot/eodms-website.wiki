# EODMS Search Service

The EODMS OGC Search Service is a modern, standards-based search interface launched in 2026 to replace the aging proprietary REST API. This service represents CCMEO's commitment to adopting and championing OGC (Open Geospatial Consortium) standards, ensuring interoperability and accessibility for all users.

## What is the OGC STAC and Features API?

The service implements OGC STAC (SpatioTemporal Asset Catalog) as well as the foundational OGC Features standardS, widely-adopted specifications for searching and discovering geospatial data. For more information, see [OGC STAC Specification](https://stacspec.org/).

## Getting Started

### STAC Browser

You can access the EODMS search service through the Radiant Earth STAC Browser:

**For Search:** Visit [https://radiantearth.github.io/stac-browser/#/search/external/www.eodms-sgdot.nrcan-rncan.gc.ca/search?.language=en](https://radiantearth.github.io/stac-browser/#/search/external/www.eodms-sgdot.nrcan-rncan.gc.ca/search?.language=en) to:
- Search by geographic area, date range, and data type
- Preview available imagery

<img alt="image" src="https://github.com/user-attachments/assets/375b9c9e-7f80-496c-8ac5-2abab0158235" />


**For Browse:** Visit [https://radiantearth.github.io/stac-browser/#/external/eodms-sgdot.nrcan-rncan.gc.ca/search](https://radiantearth.github.io/stac-browser/#/external/eodms-sgdot.nrcan-rncan.gc.ca/search) to:
- Browse and filter available Earth observation datasets
- Explore collections and metadata

<img alt="image" src="https://github.com/user-attachments/assets/851a8d90-48e9-4ad7-9394-c6ad0697c002" />


## Using the Search Service in QGIS

QGIS has native support for OGC STAC services. Follow these steps to connect to the EODMS search service:

### Step 1: Open QGIS
Launch QGIS on your computer.

### Step 2: Access the Data Source Manager

<img alt="image" src="https://github.com/user-attachments/assets/a5a322e9-ca41-4b27-b257-a844d235f797" />

- Go to the **Layer** menu, select **Add Layer**, select **WFS/OGC API - Features Layer**.
- Select **New**
- Enter the following details:
  - **Name:** EODMS Search Service
  - **URL:** `www.eodms-sgdot.nrcan-rncan.gc.ca/search`
- Set feature limit to **100 features per page** for optimal performance
- Maximum recommended limit: **500 features** to avoid timeouts and performance degradation
- (Optional) Under Authentication, click "+"
  - **Name:** EODMS AAA Service
  - Change **API Header** to **OAuth2 authentication**
  - **Grant flow**: Resource Owner
  - Token URL: `https://www.eodms-sgdot.nrcan-rncan.gc.ca/aaa/v1/login`
  - Refresh URL: `https://www.eodms-sgdot.nrcan-rncan.gc.ca/aaa/v1/refresh`
  - Username: _Your EODMS Username_
  - Password: _Your EODMS Password_
  - Click **Save**

<img alt="image" src="https://github.com/user-attachments/assets/83dc760e-c798-436b-8777-a057a70615d8" />

- Click **OK**

### Step 3: Browse and Select Data
- Click **Connect**
- Browse available collections
- Click and drag datasets into your map to add them to your project

<img alt="image" src="https://github.com/user-attachments/assets/2be17614-b65f-4bc4-85e2-a57b0a8651f9" />


## Support

For technical issues or questions about the EODMS Search Service, please contact the EODMS team or visit our support portal.

## Additional Resources

- [QGIS Documentation](https://docs.qgis.org/)
- [EODMS Main Website](https://www.nrcan.gc.ca/)
