# VIN Verification & data integration Guide

For an automotive parts business, "VIN Integration" actually requires two distinct pieces of data working together:

1.  **VIN Decoder**: Translates the 17-digit VIN into a Year/Make/Model/Engine/Trim.
2.  **Parts Catalog (Fitment)**: Maps that Vehicle to specific Part Numbers (usually using the ACES standard).

## 1. Where to get the APIs?

### **Option A: Free / Government (Basic)**
*   **Provider**: **NHTSA vPIC API** (National Highway Traffic Safety Administration)
*   **Cost**: Free
*   **Use Case**: Validating a VIN is real and getting basic Year/Make/Model.
*   **Limitation**: Does not tell you which parts fit. You still need your own database to match "2018 Ford F-150" to "Brake Pad #123".
*   **Website**: `vpic.nhtsa.dot.gov/api`

### **Option B: Pro Automotive APIs (Recommended for E-commerce)**
These providers often offer both decoding + detailed attributes.

*   **DataOne Software**: The gold standard for accuracy. Expensive but necessary for high-volume reliable shops.
*   **VinAudit**: More affordable, good for vehicle history and specs.
*   **MarketCheck**: Strong inventory and detailed specs.

## 2. The "Parts" Connection (ACES & PIES)
To guarantee "Verification" (e.g., "This pad fits this VIN"), you need an **ACES** (Aftermarket Catalog Exchange Standard) database.

*   **SEMA Data Co-op (SDC)**: The industry source for aftermarket parts data.
*   **Direct Manufacturer Data**: Brands like Bosch or Denso often provide their own application guides via API or CSV.

## 3. Recommended Implementation Strategy

For your MVP (Merchant of Record model):

1.  **Frontend**: Keep the UI we built.
2.  **Backend (Mock for now)**:
    *   Use **NHTSA (Free)** to decode the VIN.
    *   Match the decoded "Vehicle ID" against your local product tags.

### Example Code (NHTSA Integration)
You can test this URL in your browser right now:
`https://vpic.nhtsa.dot.gov/api/vehicles/decodevin/5UXWX7C5*BA?format=json`

We could add a simple service helper in `src/services/vinApi.js` to fetch this data.
