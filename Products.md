#Products 

The CRX-Catalog is composed by products. A product can be a good and/or service that are available for retail sale.

## Common attributes
* Unique CRX-Catalog **ID** 
	* Randomically generated
	* Not editable
	* ID is a 32-bit unsigned integer, ranging from 0 to 4,294,967,295
	* Also, it can be represented by an up 7 chars long, easy to type string 
Same unique ID, but represented as an up to 7 chars string
* A [**type**](Product_Types) relationship (mandatory)
* A [**brand**](Brands) relationship (mandatory, "no brand/generic" if is the case)
* One or more **product variants**
	* All products have at least **one variant**
	* **MSRP** (Manufacturer's Suggested Retail Price) 
	* GS1 **GTIN** (Global Trade Item Number)
	* **MPN** (Manufacturer Part Number)
* Zero or more [**classes**]
## Features
* Audit trail
* Function to make a product copy (bring all attributes and ask first for unique values like GTIN and MPN)
* Disable a product (no deletion, set a disable date/time)
* [Product name/description generator](Product-Name-Generator) Use templates and product attributes to automatically generate product name and descriptions for integration with other systems.