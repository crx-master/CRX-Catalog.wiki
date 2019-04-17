The CRX-Catalog is composed by products. A product can be a good and/or service that are available for retail sale.

## Common attributes
* [Product **type**](Product_Types) relationship (mandatory)
* [**Brand**](Brands) (mandatory, "no brand/generic" if is the case)
* **Product variants**
	* All products have at least **one variant**
	* **MSRP** (Manufacturer's Suggested Retail Price) 
	* GS1 **GTIN** (Global Trade Item Number)
	* **MPN** (Manufacturer Part Number)

## Features
* Audit trail
* Function to make a product copy (bring all attributes and ask first for unique values like GTIN and MPN)
* Disable a product (no deletion, set a disable date/time)