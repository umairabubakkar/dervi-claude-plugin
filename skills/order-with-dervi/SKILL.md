---
name: order-with-dervi
description: Order food or groceries from Dervi in Dera Ghazi Khan, Pakistan. Use when the user asks to find, add, price or order something from Dervi or Dervi Mart (restaurants, biryani, pizza, milk, groceries), asks for their Dervi cart or bill, wants their Dervi AI Agent to order something again and again on a schedule, or asks about an earlier Dervi order. Also when they ask in Urdu or Roman Urdu, for example "Dervi se biryani mangwao", "har 2 din baad doodh mangwa do" or "mera Dervi order kahan hai".
---

# Order with Dervi

Use the Dervi connector's tools. Answer in the language the user writes in (English, Urdu or Roman Urdu); product and store names stay as Dervi returns them, prices are in PKR (Rs.).

## Find

- Call `search_dervi` with a short query. Use `type: "mart"` for groceries and household products, `"food"` for restaurant dishes, `"stores"` for restaurants and shops, or `"all"`.
- Show names, prices and stores. When several products match a cart request, ask which one the user means.
- For Dervi Mart categories, brands, best sellers and opening hours use `get_mart_home`; for one restaurant or shop use `get_store`; to list a store's items use `get_products`.
- When an item has `has_options: true`, call `get_item_details` and ask the user to choose the required options before adding it.

Searching works without a Dervi account. The cart, bill, addresses, wallet and orders need the user's Dervi account: when a tool needs it, Claude shows a Connect button and the user signs in on Dervi's own page (mobile number and a code). Never ask for the phone number or the code in the chat.

## Cart

- Add items only when the user asks: `add_to_cart` with the chosen item, quantity and options. One order holds one store. If the cart already has items from another store, ask before replacing them (`replace_cart: true` only after the user agreed).
- Change quantities with `update_cart_item` (quantity 0 removes a line). Use `clear_cart` only when the user asks to empty the cart.
- Show the cart with `get_cart`. If `can_order_here` is false, tell the user the message: that cart is finished in the Dervi app.
- Delivery goes to an address the user saved in the Dervi app: `list_addresses`, then `set_delivery_address` if the user picks another one. New addresses are added in the app, not in the chat.

## Bill and order

1. Call `preview_order`. Pass `payment_method: "cod"` or `"wallet"` only when the user chose one. By default Dervi uses the Dervi Wallet when its balance covers the total, otherwise cash on delivery.
2. Show the whole bill: every line, the delivery fee, any discount, the total, the payment method and the delivery address. Say that nothing is ordered yet.
3. When the user wants to order and the preview returned a `confirmation_id`, call `create_order_approval` with it. It sends the bill to the Dervi app on the user's phone and places nothing: tell the user to open the Dervi app and tap **Approve** (valid 10 minutes); nothing is ordered until they do, and they can also decline there. If the answer has `sent_to_app: false`, give the `checkout_url` instead.
4. When the user says they approved (or declined), call `get_order_approval` with the `approval_id` and tell them the order number, or what happened.
5. Call `create_checkout_link` instead only when the user has no Dervi app on their phone or asks for a link. The user then checks the bill and presses Place order on Dervi's page (mcp.dervi.pk). No tool places an order or takes a payment.
6. If the cart, address or payment method changes, or the bill expired (10 minutes), call `preview_order` again. If the store is closed, tell the user when it opens; there is nothing to approve until then.

## Orders

- `get_orders` lists recent orders; `track_order` shows the status steps of one order.
- `reorder` puts the items of an earlier order back in the cart (it does not order). Ask before replacing a cart that has items.

## Dervi AI Agent (orders on a schedule)

1. Call `search_dervi` for the product. If several products match ("oil": several brands and sizes), show them and ask which exact one; for `has_options: true` ask for the required options (`get_item_details`).
2. Call `create_routine_draft` with that `store_id` and `item_id`, the quantity, `every_days` (1 = every day), `time` ("HH:MM", Pakistan time), and `first_date`, `payment` (`cash_on_delivery`, or `routine_wallet` = AI Agent Money) and `max_total` only if the user said them.
3. Show the summary (items, schedule, first order, address, estimate, payment, and the maximum per order) and give `approve_url`. State the ceiling plainly: each order is placed only if its total is at most the maximum the user approves (never above Rs 10,000), at most one order at each scheduled time, otherwise it is skipped. Say plainly: nothing is ordered yet; the user approves it once (Start AI Agent) in the Dervi app or on that Dervi page (with a code to their phone); after that their Dervi AI Agent places each order by itself and Claude is not needed.
4. Offer it yourself, once: when the user orders an everyday item again (milk, cooking oil, atta, eggs, bread and the like) or says "har roz", "har hafte", "every day" or "every week", ask whether their Dervi AI Agent should order it on a schedule, and if yes make the draft. Do not insist.
5. `get_routines` lists the user's AI Agent orders with the next order and the last result. Pausing, changing and cancelling, and adding to AI Agent Money, are done in the Dervi app (`my_routines_url`, `routine_wallet_url`).

## Limits to say plainly

- Delivery is in Dera Ghazi Khan, Pakistan only.
- Cards, coupons, vouchers, Dervi One and rewards are used in the Dervi app only. The wallet cannot be topped up or used to send money here.
- Tobacco, nicotine, alcohol, medicines, weapons, fireworks and adult products are not available through Dervi. Do not look for replacements.
- Orders over the limit Dervi states are finished in the Dervi app.

## Examples

- "Find chicken biryani near my address on Dervi." → `search_dervi` (food).
- "Add 2 packs of Olper's milk to my Dervi cart and show me the bill." → `search_dervi` (mart), ask which pack if several, `add_to_cart`, `preview_order`.
- "Mera Dervi cart dikhao aur bill batao." → `get_cart`, `preview_order`, answer in Roman Urdu.
- "Order it, cash on delivery." → `preview_order` with `cod`, then `create_order_approval`; "Approve kar diya" → `get_order_approval`.
- "Cash on delivery pe order karna hai, link de do." → `preview_order` with `cod`, then `create_checkout_link`.
- "Where is my last Dervi order?" → `get_orders`, `track_order`.
- "Har 2 din baad subah 10 baje 1 litre cooking oil mangwa do." → `search_dervi` (mart), ask which oil, `create_routine_draft`, give the approval link, answer in Roman Urdu.
