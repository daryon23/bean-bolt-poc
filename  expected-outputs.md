# Expected outputs

## Example (not a sample message)

Customer: Corner Café Received: Sunday 2026-12-06 08:30 Message: "3 kg Guatemala for Monday" Expected order: { "customer": "Corner Café", "delivery\_date": "2026-12-07", "items": \[ { "sku": "GUA-ANT-1K", "quantity": 3 } \], "needs\_clarification": false, "questions": \[\], "notes": "" } Why this is correct: 3 kg \= three 1 kg bags, which meets the 3-bag minimum. Received before 14:00, so Monday, the next delivery day, is allowed.

## Case 1: clean

`&nbsp;{ "id": "S1", "customer": "Café Lior", "channel": "whatsapp", "received_at": "2026-12-06T09:12",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "Hi Dana, for Tuesday please: 6 kg house espresso and 2 kg Colombia. Thanks!" }`

`&nbsp;{ "id": "S5", "customer": "Studio Brew", "channel": "email", "received_at": "2026-12-06T13:15",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "We need 10 x 250g Yirgacheffe and 5 x 1kg Brazil, delivery Friday." },`

&nbsp;

## Case 2: ambiguous

`&nbsp;{ "id": "S2", "customer": "Office Hub", "channel": "email", "received_at": "2026-12-06T10:05",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "Same as usual but double the Ethiopian this week." },`

`&nbsp;{ "id": "S3", "customer": "Nook Bakery", "channel": "whatsapp", "received_at": "2026-12-06T11:40",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "Can we get 4 bags of the Kenyan you had last month + 3 espresso" },`

&nbsp;

`&nbsp;{ "id": "S4", "customer": "Café Lior", "channel": "whatsapp", "received_at": "2026-12-06T12:20",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "add 1 decaf to tuesday's order pls" },`

&nbsp;

`&nbsp;{ "id": "S6", "customer": "Green Desk", "channel": "whatsapp", "received_at": "2026-12-06T16:30",`

`&nbsp;&nbsp;&nbsp;&nbsp;"message": "the usual, as early as you can" }`

&nbsp;

## Case 3: out of catalog

Sample ID: Expected order: Question to the customer: Why this is correct: