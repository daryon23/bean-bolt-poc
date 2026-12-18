# Bean & Bolt order intake POC

## Customer

\<Bean & Bolt Roasters is a specialty coffee roaster. It sells roasted beans wholesale to about 40 cafés, bakeries and offices\>

## What this app does

\<It sells roasted beans wholesale to about 40 cafés, bakeries and offices, and delivers Sunday to Thursday\> \<the order in the order format below, or a clear question to send back to the customer when the message is not enough\>

## Data

- Catalog: catalog.json (`[`  
- `[`  
- `&nbsp;&nbsp;{ "sku": "ETH-YIR-1K", "name": "Ethiopia Yirgacheffe", "roast": "light", "bag": "1 kg", "price": 120 },`  
- `&nbsp;&nbsp;{ "sku": "ETH-YIR-250", "name": "Ethiopia Yirgacheffe", "roast": "light", "bag": "250 g", "price": 36 },`  
- `&nbsp;&nbsp;{ "sku": "COL-HUI-1K", "name": "Colombia Huila", "roast": "medium", "bag": "1 kg", "price": 105 },`  
- `&nbsp;&nbsp;{ "sku": "GUA-ANT-1K", "name": "Guatemala Antigua", "roast": "medium", "bag": "1 kg", "price": 115 },`  
- `&nbsp;&nbsp;{ "sku": "BRA-CER-1K", "name": "Brazil Cerrado", "roast": "medium-dark", "bag": "1 kg", "price": 90 },`  
- `&nbsp;&nbsp;{ "sku": "HOUSE-ESP-1K", "name": "House Espresso blend", "roast": "dark", "bag": "1 kg", "price": 95 },`  
- `&nbsp;&nbsp;{ "sku": "HOUSE-ESP-250", "name": "House Espresso blend", "roast": "dark", "bag": "250 g", "price": 28 },`  
- `&nbsp;&nbsp;{ "sku": "DECAF-COL-1K", "name": "Decaf Colombia", "roast": "medium", "bag": "1 kg", "price": 110 }`  
- `]`  
- &nbsp;  
- Sample messages: six messages. Sunday 6 December 2026 is the day the messages arrive.  
- Order format: he 8 products. Prices are per bag, in ILS  
- {  
- &nbsp;&nbsp;"customer": "Harbor Books Café",  
- &nbsp;&nbsp;"delivery\_date": "2026-12-09",  
- &nbsp;&nbsp;"items": \[  
- &nbsp;&nbsp;&nbsp;&nbsp;{ "sku": "GUA-ANT-1K", "quantity": 2 },  
- &nbsp;&nbsp;&nbsp;&nbsp;{ "sku": "BRA-CER-1K", "quantity": 2 }  
- &nbsp;&nbsp;\],  
- &nbsp;&nbsp;"needs\_clarification": false,  
- &nbsp;&nbsp;"questions": \[\],  
- &nbsp;&nbsp;"notes": ""  
- }  
- &nbsp;

## Rules (always apply, no judgment needed)

- An order can contain only items from the catalog, by SKU.  
- Quantities are whole bags.  
- The minimum order is 3 bags.  
- Deliveries are Sunday to Thursday. There are no deliveries on Friday or Saturday.  
- An order received before 14:00 can be delivered on the next delivery day. An order received at 14:00 or later can be delivered on the delivery day after that, at the earliest.  
- "The usual" means the customer's standing order (below).  
- When the message does not say which bag size, ask. Do not guess.  
- When the message asks for an item that is not in the catalog, do not substitute. Ask.

&nbsp;

## Judgment calls (when to decide, when to ask)

- \<when Claude may interpret, for example "the usual"\>  
- \<when Claude must ask instead, with the question to ask\>

## Never

- payments, invoices, stock levels, and sending anything to customers

## Example

Message:&nbsp;

| Customer | Standing order |
| :---- | :---- |
| Office Hub | 4 × ETH-YIR-1K, 2 × HOUSE-ESP-1K |
| Green Desk | 3 × COL-HUI-1K |

Order: `[`

`&nbsp;&nbsp;{ "id": "S1", "customer": "Café Lior", "channel": "whatsapp", "received_at": "2026-12-06T09:12",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "Hi Dana, for Tuesday please: 6 kg house espresso and 2 kg Colombia. Thanks!" },`

`&nbsp;&nbsp;{ "id": "S2", "customer": "Office Hub", "channel": "email", "received_at": "2026-12-06T10:05",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "Same as usual but double the Ethiopian this week." },`

`&nbsp;&nbsp;{ "id": "S3", "customer": "Nook Bakery", "channel": "whatsapp", "received_at": "2026-12-06T11:40",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "Can we get 4 bags of the Kenyan you had last month + 3 espresso" },`

`&nbsp;&nbsp;{ "id": "S4", "customer": "Café Lior", "channel": "whatsapp", "received_at": "2026-12-06T12:20",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "add 1 decaf to tuesday's order pls" },`

`&nbsp;&nbsp;{ "id": "S5", "customer": "Studio Brew", "channel": "email", "received_at": "2026-12-06T13:15",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "We need 10 x 250g Yirgacheffe and 5 x 1kg Brazil, delivery Friday." },`

`&nbsp;&nbsp;{ "id": "S6", "customer": "Green Desk", "channel": "whatsapp", "received_at": "2026-12-06T16:30",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "the usual, as early as you can" }`

`]`

&nbsp;

&nbsp;

&nbsp;

&nbsp;