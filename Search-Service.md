# EODMS Search Service

The EODMS OGC Search Service is a modern, standards-based search interface launched in 2026 to replace the aging proprietary REST API. This service represents CCMEO's commitment to adopting and championing OGC (Open Geospatial Consortium) standards, ensuring interoperability and accessibility for all users.

## What is OGC STAC?

The service implements OGC STAC (SpatioTemporal Asset Catalog) standards as well as the foundational OGC Features standard, widely-adopted specifications for searching and discovering geospatial data. This ensures your searches work across multiple platforms and tools.

## Getting Started

### STAC Browser

You can access the EODMS search service through the Radiant Earth STAC Browser:

**For Search:** Visit [https://radiantearth.github.io/stac-browser/#/search/external/www.eodms-sgdot.nrcan-rncan.gc.ca/search?.language=en](https://radiantearth.github.io/stac-browser/#/search/external/www.eodms-sgdot.nrcan-rncan.gc.ca/search?.language=en) to:
- Search by geographic area, date range, and data type
- Preview available imagery
- Access download options

**For Browse:** Visit [https://radiantearth.github.io/stac-browser/#/external/eodms-sgdot.nrcan-rncan.gc.ca/search](https://radiantearth.github.io/stac-browser/#/external/eodms-sgdot.nrcan-rncan.gc.ca/search) to:
- Browse and filter available Earth observation datasets
- Explore collections and metadata

## Using the Search Service in QGIS

QGIS has native support for OGC STAC services. Follow these steps to connect to the EODMS search service:

### Step 1: Open QGIS
Launch QGIS on your computer.

### Step 2: Access the Data Source Manager
- Go to the **Layer** menu and select **Add Layer**
- Navigate to **Browser** panel on the left

### Step 3: Add OGC Features Service
- In the Browser panel, right-click on **WFS** (Web Feature Service)
- Select **New Connection**
- Enter the following details:
  - **Name:** EODMS OGC Features
  - **URL:** `www.eodms-sgdot.nrcan-rncan.gc.ca/search`

**Performance Recommendations:**
- Set feature limit to **100 features per page** for optimal performance
- Maximum recommended limit: **500 features** to avoid timeouts and performance degradation

### Step 4: Browse and Select Data
- Once connected, expand the EODMS OGC Features service in your Browser
- Browse available collections and datasets
- Click and drag datasets into your map to add them to your project

### Step 5: Refine Your Search
- Use the search filters to narrow results by:
  - Geographic extent (draw on map or input coordinates)
  - Date range
  - Cloud cover
  - Data type/collection

## Support

For technical issues or questions about the EODMS Search Service, please contact the EODMS team or visit our support portal.

## Additional Resources

- [OGC STAC Specification](https://stacspec.org/)
- [QGIS Documentation](https://docs.qgis.org/)
- [EODMS Main Website](https://www.nrcan.gc.ca/)
