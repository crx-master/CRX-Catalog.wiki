The CRX-Catalog is composed by products. A product can be a good or service that is available for retail sale.

## Common attributes
* A unique ID (long integer), ex.: _121903293874_;
* A [**type**](Product_Types) relationship (mandatory), ex.: _Smartphone_ type;
* A [**brand**](Brands) relationship (mandatory, "no brand/generic" if is the case), ex.: _Samsung_ brand;
* One or more **product variants**
	* All products have at least **one variant**
	* **MSRP** (Manufacturer's Suggested Retail Price) 
	* GS1 **GTIN** (Global Trade Item Number)
	* **MPN** (Manufacturer Part Number)

## Features
* Audit trail
* Function to make a product copy (bring all attributes and ask first for unique values like GTIN and MPN)
* Disable a product (no deletion, set a disable date/time)
* [Product name/description generator](Product-Name-Generator) Use templates and product attributes to automatically generate product name and descriptions for integration with other systems.