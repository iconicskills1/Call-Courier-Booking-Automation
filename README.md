# Call Courier Booking Automation (PostEx - Call Courier)

This n8n workflow automates end-to-end courier operations for an online Store, integrating  customer address management, courier order placement and order confirmation document generation using **PostEx (Call Courier), Google Sheets, and Google Drive**. 

The workflow is designed as a guided form-based task manager that enables non-technical staff to perform order confirmation operations through interactive forms while maintaining a centralized address phonebook and automated well documented courier documentation creating and storing.
 

## A.	Key Features:

### 1)	Interactive Form-Based Interface
* Guided task selection menu
* Confirmation prompts for sensitive operations
* User-friendly workflow navigation without direct API interaction

### 2)	Courier Order Placement
* Creates shipment orders via PostEx
* Auto-populates customer and delivery data from Google Sheets
* Supports order reference tracking and parcel weight input

### 3)	Patient Address Phonebook Management
* Add new patient delivery addresses
* Update existing patient records
* Centralized storage in Google Sheets with automatic sync

### 4)	Tracking Number Validation
* Validates Call Courier tracking numbers in real-time
* Prevents invalid or non-existent shipment updates

### 5)	Automated Load Sheet & Airway Bill Generation
* Fetches unbooked shipments
* Generates load sheets and airway bills via API
* Automatically uploads PDF documents to Google Drive folders

## B.	System Architecture Overview:

This workflow combines multiple services into a unified automation pipeline:
* n8n Forms — User input, task selection, and confirmations
* PostEx (Call Courier) API — Order creation, tracking, load sheet, and airway bill generation
* Google Sheets — Persistent phonebook and order data storage
* Google Drive — Automated document storage and archiving


## C.	Typical Use Case:
•	Online stores placing daily courier dispatch orders
•	Managing and updating customer delivery addresses
•	Generating daily shipment manifests and airway bills
•	Centralizing courier documentation without manual downloads


## D.	Requirements

Before importing and running this workflow, ensure the following are configured:
•	n8n instance (self-hosted or cloud)
•	PostEx API credentials (HTTP Header Authentication)
•	Google Sheets OAuth credentials
•	Google Drive OAuth credentials
•	Pre-created Google Sheets templates and Drive folders (IDs configurable in nodes)


## E.	Keywords:

* #CourierAutomation
* #LogisticsAutomation
* #ShippingAutomation
* #OrderManagement
* #SupplyChainTech
* #DeliveryManagement
* #SmallBusinessTools
* #StartupTools
* #OperationalEfficiency
* #PaperlessOffice
* #SmartBusiness
 


## F.	Author
Developed by **Engr. Adnan Aslam**
* (92) 300 7972999
* as.associates.ryk@gmail.com
