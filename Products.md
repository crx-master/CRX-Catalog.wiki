The CRX-Catalog is composed by products. A product can be a good or a service that is available for retail sale in specific markets.

## Common attributes
* Unique CRX-Catalog **ID** 
	* Randomically generated
	* Not editable
	* ID is a 32-bit unsigned integer, ranging from 0 to 4,294,967,295
	* Also, it can be represented by a case insensitive, up 7 chars long, easy to type string 
* A [**type**](Product_Types) relationship (mandatory)
* A [**trademark**](Brands) relationship (mandatory, "no brand/generic" if is the case)
* Made in [**country**](Countries) (optional)
* One or more **product variants**
	* All products have at least **one variant**
	* Market(Markets) relationship 
	* **MSRP** (Manufacturer's Suggested Retail Price)
 	* GS1 **GTIN** (Global Trade Item Number)
	* **MPN** (Manufacturer Part Number)
	* Zero or more [**images**](Product-Images) relationships
* Zero or more [**classes**](Product-Classes) relationships
* Zero or more [**relationships with other products**](Product-Relationships)
## Features
* Audit trail
* Function to make a product copy (bring all attributes and ask first for unique values like GTIN and MPN)
* Disable a product (no deletion, set a disable date/time)
* [Product name/description generator](Product-Name-Generator) Use templates and product attributes to automatically generate product name and descriptions for integration with other systems.