# ACM Store API

## System Design Document

Status In progress

Timing Date to Date

Owners [Dev Singh](mailto:dsingh14@acm.illinois.edu)[Jacob Levine](mailto:jlevine4@acm.illinois.edu)

# Overview

The ACM Store will serve to allow members and non-members to purchase physical merchandise, event tickets, and more from ACM.

# Project objectives

* Migrate unreliable operations from the `merchstore` api into `core`.  
* Train members on atomic distributed transactions.  
* Reduce the number of non-existent products sold.   
* Enhance production support and reliability monitoring.

# Definition of Terms

**Product:** A distinct product or event offering. For example, “ACM Sweatshirt” or “Semi-Formal”.

**Variant:** A variation upon the product which may have different requirements. For example, sizes for the sweatshirt, or member organization (e.g. BUILT, WIDS). 

**Order:** A request to purchase a **singular product** with **one or more variants**. For example, the user would like to buy 3 ACM Sweatshirts, two large and one small.

**Cart:** Used to describe a non-confirmed/non-captured order.

**Limit:** \[Optional\] A restriction on the quantity of **products** or **variants** that a given user can buy. For example, you can only buy one sweatshirt, or two semi-formal tickets per variant. **Each product can only have one type of limit (per-product or per-variant)** and can be changed throughout the life of the product**.**

# Data Architecture

We will store our data in DynamoDB in a 3-table architecture.

## Table 1: Inventory

Name: `infra-core-api-store-inventory`  
This table stores general inventory information about a product and its variants.

**`product_id`: (PK)** A unique identifier for the product. Example: “sweatshirt\_2025”  
**`variant_id`: (SK)** A item-scope unique identifier for the variant. Example: “large”   
*Additional Attributes*  
**`product_id`:** product identifier in Stripe (likely the same for all variants)  
**`member_lists`:** An array of member lists which are considered members. Example: \[“acmpaid”, “built”\].  
**`member_price_id`:** Price ID charged for ACM members in Stripe for this variant.  
**`nonmember_price_id`:** Price ID charged for non-members in Stripe for this variant.  
**`is_open`:** Boolean indicating whether or not the product is available for purchase.  
**`exchanges_allowed`:** Boolean indicating whether you can exchange **from** this variant to a different variant (for example, false for event tickets, true for merch, or you can’t exchange from specific variants).  
**`inventory_count` :** The original number of this variant available.  
**`sold_count`:** The number of this variant sold.  
**`name`:** The user-friendly name of this product.  
**`description`:** The user-friendly description of this product.  
**`image_url`:** The URL for the image to show in the product listing  
**`limit_configuration`:** An optional object containing:  
	**`type`:** “per\_variant” | “per\_product”  
	**`quantity`:** number \> 0

The Price and Product IDs in Stripe are likely the same for all variants, but can be configured to be different.

## Table 2: Carts And Orders

Name: `infra-core-api-store-carts-orders`

**`order_id`: (PK)** A UUIDv4 to represent the unique ID of the order.  
**`line_item_id`: (SK)** A UUIDv4 to represent the unique ID of the line item. For example, if the user purchases 3 ACM sweatshirts, each sweatshirt is its own line item, even if they are the same variant.  
*Additional Attributes*  
**`item_id`**: The Item ID which refers to an entry in the Inventory table.  
**`created_at`:** ISO-8601 timestamp of order created time.  
**`confirmed_at`:** ISO-8601 timestamp of order confirmed time.  
**`variant_id`**: The Item ID which refers to an entry in the Inventory table.  
**`stripe_payment_id`:** The Stripe Payment Intent ID for this purchase.  
**`status`**: “PENDING” | “ACTIVE” | “REFUNDED” | “CANCELLED”  
**`refund_id`**:  An optional string containing the Stripe reference ID for the refund.

Create a global secondary index with PK `item_id` and SK `created_at`.

## Table 3: Limit Records 

Name: `infra-core-api-store-limits`

**`user_id`: (PK)** The user’s email  
**`limit_id`: (SK)** Either `{PRODUCT_ID}` or `{PRODUCT_ID}#{VARIANT_ID}`  
*Additional Attributes*  
**`quantity`**:  The number of this limit that has been used.

# Operations List

Specifics are a TODO for [Dev Singh](mailto:dsingh14@acm.illinois.edu), but the main difference from the previously proposed architecture is that at checkout we don’t automatically capture the payment, we instead pre-authorize the payment and then capture payment after we get the stripe webhook and confirm we have inventory to sell.

**Checking Out**

When creating checkout sessions, we do a transact write item to first sanity check available inventory and then create a cart entry. We also check the variant limit. Enforce that one cart can’t have more than 25 items to prevent requiring multiple transactions.

**Webhook response**  
When responding to the webhook, set the status of the order ID and increment the sold counter in a transaction for each item, with a conditional check to make sure that the order is currently in the PENDING state and that selling the item won’t cause an oversell, and that they’re within the variant limit. If the PENDING check fails, move on to the next step. If the oversell check fails, notify the customer that their order was cancelled, and set the order to the “CANCELLED” stage.

Now that we have created the ticket, claim the Stripe pending payment. If the claiming process fails because we’ve already claimed it, move on. If the claiming process fails otherwise, cancel everything in the order and revert the changes (but add a few retries to this process; this should only fail if we’re trying to charge the preauth more than 4 days after it was authorized). Then, **if this is the first time we claim the ticket**, set the confirmed\_at attribute and send the customer their confirmation/ticket (remember that webhook processing should be idempotent). In the same transaction, also increase the Limit records for all limit ID for that product and variant (in case we want to change the limit type later).

**TODO: figure out eligibility checks for exchanges (it’s just a few things wrapped in TransactWriteItems).** 

# Tradeoffs

**No in-progress cart limitations**  
Since 1\) DynamoDB TTL doesn’t guarantee immediate deletion, and 2\) we don’t track expiry events, if the customer loses the race for the last available product/variant, then their order will be cancelled instead of them being prevented from ordering it in the first place. We could use Redis for immediate TTL expiry, use DynamoDB streams to track expiry events, or have a cron job to expire carts, but this tradeoff is acceptable now as we have low volume and don’t see the need to introduce additional complexity.  
