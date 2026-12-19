# Chocolate Shipments Sales & Operations Analytics (Power BI)

## 📌 Project Overview
An interactive **Power BI Web** executive dashboard analyzing chocolate shipment performance—tracking current-year vs. prior-year revenue and box trends, geographic distribution, and individual salesperson results.

## 📊 Dashboard Preview
<img width="1470" height="956" alt="Screenshot 2026-12-18 at 7 03 41 AM" src="https://github.com/user-attachments/assets/79139cc1-a526-4d44-be8f-5c19bc601ff9" />

## 🗂️ Data Architecture & Modeling
* **Source Data:** Multi-sheet Excel dataset hosted via GitHub Raw Web URL (`sample-chocolate-shipments-data-all-Apr-2025.xlsx`).
* **Data Prep (Power Query Online):** Connected directly to 5 clean Excel Tables, standardized data types (`Date`, `Decimal`, `Whole Number`, and `Text` keys), and merged required lookup fields.
* **Data Model (Star Schema):**
  * **Fact Table:** `shipments` (`ShipmentID`, `Shipdate`, `Amount`, `Boxes`, `Order_Status`, `PID`, `SPID`, `GID`)
  * **Dimension Tables:** `products`, `people` (including dynamic **Image URL** profile photos), `locations`, and `calendar`.
  * <img width="1312" height="517" alt="image" src="https://github.com/user-attachments/assets/a3ba2370-058d-48cb-b07d-883ee7cc1d93" />

## 🧮 Key Metrics & Explicit DAX Measures
* **Total Amount:** `SUM(shipments[Amount])`
* **Total Cost:** `SUM(shipments[Cost])`
* **Total Boxes:** `SUM(shipments[Boxes])`
* **Total Profit:** `[Total Amount] - [Total Cost]`
* **Profit %:** `DIVIDE([Total Profit], [Total Amount], 0)`
* **Time Intelligence:** `Total Amount (Last Year)` and `Boxes (Last Year)` for CY vs. PY trend comparisons.

## 🎨 Key Features & Visuals
* **Amount CY vs. PY & Boxes CY vs. PY (Line Charts):** Monthly trend comparisons tracking year-over-year revenue and shipment volume.
* **Shipments Count by Boxes (Column Chart):** Distribution view of shipment sizes.
* **Amount by Geo (Donut Chart):** Regional revenue breakdown.
* **Salesperson Performance Table:** Displays total amount, boxes sold, profit margin, and **rendered profile photos** using Power BI's `Image URL` data category.

## 💡 Key Business Insights
* **[Top Sales Performer]:** Highlight the leading salesperson from your table (e.g., *Ponnian* at **$11.7M** / **58.85%** profit).
* **[Overall Revenue & Margin]:** Total portfolio re<img width="1414" height="761" alt="image" src="https://github.com/user-attachments/assets/52ec818b-3eaa-4e4a-bbfd-e0a201fa8566" />
venue of **$55.9M** across **3.48M boxes**, maintaining a **57.55%** overall profit margin.
* **[Regional Focus]:** Call out the top-performing geography from your *Amount by Geo* chart and one actionable recommendation for lower-performing regions.
<img width="1438" height="763" alt="Screenshot 2026-12-18 at 6 16 04 PM" src="https://github.com/user-attachments/assets/cb0892ec-0366-4463-b293-955e5a92c591" />
<img width="1426" height="787" alt="Screenshot 2026-12-18 at 6 16 43 PM" src="https://github.com/user-attachments/assets/131b1bd5-1ff0-43ac-b3d6-818721a7cb3a" />

<img width="1431" height="589" alt="Screenshot 2026-12-18 at 6 23 17 PM" src="https://github.com/user-attachments/assets/bc88ded9-1a79-4b90-978f-eb9cc7476d9f" />
<img width="1347" height="670" alt="Screenshot 2026-12-18 at 6 23 43 PM" src="https://github.com/user-attachments/assets/6a8fbd22-0392-4d85-be1c-950bd62db6a9" />
<img width="1429" height="600" alt="Screenshot 2026-12-18 at 6 24 07 PM" src="https://github.com/user-attachments/assets/72ecf4b0-a743-45d2-a24a-84d597b477d1" />
<img width="1432" height="647" alt="Screenshot 2026-12-18 at 6 24 29 PM" src="https://github.com/user-attachments/assets/86c05e0f-b537-4de2-b410-ca1bde7bd77c" />
<img width="1425" height="613" alt="image" src="https://github.com/user-attachments/assets/fd5cca31-991c-491d-b21f-aa1d9cdc915b" />

