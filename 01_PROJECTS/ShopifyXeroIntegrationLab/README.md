---

# Implementation Screenshots

## 1. Overall Workflow

![Overall Workflow](Screenshots/01_Overall_Workflow.png)

**Description**

Displays the complete n8n workflow used to synchronize Shopify products with Xero.

---

## 2. Shopify Webhook

![Shopify Webhook](Screenshots/02_Webhook.png)

**Description**

Receives the Shopify Product Update webhook event and starts the workflow execution.

---

## 3. Edit Fields

![Edit Fields](Screenshots/03_Edit_Fields.png)

**Description**

Normalizes the Shopify payload into a standard structure used throughout the workflow.

Mapped fields include:

- SKU
- Product Name
- Description
- Unit Price

---

## 4. Xero HTTP Request

![HTTP Request](Screenshots/04_HTTP_Request.png)

**Description**

Queries Xero for an existing inventory item using the Shopify SKU.

**HTTP Method**

GET

**Endpoint**

```
/Items
```

**Query**

```
where=Code=="{{$json.Code}}"
```

This optimization avoids downloading the complete Xero inventory list and retrieves only the matching product.

---

## 5. Merge Node

![Merge](Screenshots/05_Merge.png)

**Description**

Combines the normalized Shopify record with the corresponding Xero record into a single dataset for comparison.

---

## 6. JavaScript Compare Engine

![JavaScript Compare](Screenshots/06_JavaScript.png)

**Description**

Executes the business rules to determine the required action.

Possible results:

- CREATE
- UPDATE
- SKIP

This node compares Shopify data against the matching Xero inventory item and returns the appropriate action.

---

## 7. Switch Node

![Switch Node](Screenshots/07_Switch.png)

**Description**

Routes execution according to the action returned by the JavaScript comparison engine.

Possible routes:

- CREATE
- UPDATE
- SKIP

Each branch performs only the required operation.

---

## 8. Product Created

![Product Created](Screenshots/08_Create_Product.png)

**Description**

Demonstrates successful creation of a new inventory item in Xero after no matching SKU was found.

Validation performed:

- Item created
- SKU matches Shopify
- Inventory item enabled
- Price synchronized

---

## 9. Product Updated

![Product Updated](Screenshots/09_Update_Product.png)

**Description**

Shows successful synchronization after an existing Shopify product was modified.

Validation performed:

- Existing ItemID located
- Selling price updated
- Description synchronized
- Update completed successfully

---