# Dervi

![Dervi](.claude-plugin/icon.png)

Order food and groceries from [Dervi](https://dervi.pk/) in Dera Ghazi Khan, Pakistan, from a conversation with Claude. Search restaurants, dishes and Dervi Mart products, fill your Dervi cart, see the exact bill, and follow your orders. You can write in English, Urdu or Roman Urdu.

This plugin contains:

- the **Dervi connector**: Dervi's remote MCP server at `https://mcp.dervi.pk/claude/mcp`, run by Gsm Player Pvt Ltd, the company behind Dervi;
- the **order-with-dervi** skill, which tells Claude the order of the steps: search, cart, bill, approval in the Dervi app (or the checkout link), tracking, Dervi AI Agent orders.

It contains no programs, scripts or hooks, and it runs nothing on your computer.

## Use it

1. Install the plugin, then open its **Connectors** tab and connect **Dervi** (in Claude Code it connects by itself; run `/mcp` to sign in).
2. Ask, for example:
   - "Find chicken biryani near my address on Dervi."
   - "Add 2 packs of Olper's milk to my Dervi cart and show me the bill."
   - "Mera Dervi cart dikhao aur bill batao."
   - "Where is my last Dervi order?"
3. Searching works without an account. When Claude needs your cart, bill or orders it shows a **Connect** button. Sign in on Dervi's page (mcp.dervi.pk) with your Dervi mobile number and the code Dervi sends you by SMS or WhatsApp. Never type the code in the chat.
4. Claude shows you the whole bill and sends it to the Dervi app on your phone. **You** check it there and tap **Approve and place order** (or Decline). Without the app, Claude gives you a link to Dervi's checkout page, where you press **Place order**. No tool places an order or takes a payment.

You need a Dervi account with a Pakistani mobile number and a saved delivery address in Dera Ghazi Khan. Payment is from your Dervi Wallet when it covers the total, otherwise cash on delivery. Tobacco, nicotine, alcohol, medicines, weapons, fireworks and adult products are not available.

Help: https://mcp.dervi.pk/claude and https://dervi.pk/contact-us/ (info@dervi.pk).

## Spending limits of Dervi AI Agent orders

Dervi AI Agent orders are optional repeat orders (for example 1 litre of milk every day at 9 AM). After you approve one, Dervi places each order at its time without asking again, so every one has a ceiling you choose:

- **Per order:** you set a maximum total when you approve it in the Dervi app or on Dervi's page (Dervi suggests the estimate plus 20%). The highest maximum allowed is **Rs 10,000 per order**. If the bill on the day is above your maximum, that order is skipped and you are told; it is never placed.
- **Per period:** at most **one order at each scheduled time**, every 1 to 30 days, as you chose. A missed time is skipped, never made up later. You can have at most 10 AI Agent orders.
- **How it is paid:** cash on delivery (you pay the rider at the door) or AI Agent Money, a separate balance you fill yourself from Dervi Money, at most **Rs 50,000**. An order is only paid from it when the balance covers it; it is never topped up by itself and nothing is charged to a card.
- **Control:** every order placed or skipped is sent to you as a notification. Pause, change or cancel any time in the Dervi app; a change needs your approval again. Claude only makes a draft: nothing is ordered until you approve it yourself in Dervi.

## Tools of the connector

| Tool | What it does | Reads or changes |
|---|---|---|
| `search_dervi` | Search dishes, Dervi Mart products and stores | read |
| `get_mart_home` | Dervi Mart: open or closed, hours, categories, brands, best sellers | read |
| `get_store` | One restaurant or shop: hours, minimum order, menu categories | read |
| `get_products` | Items of one store, by category, brand or words | read |
| `get_item_details` | Options and add-ons of one item | read |
| `get_cart` | Your Dervi cart | read (account) |
| `add_to_cart` | Add an item; can replace the cart after you agree | change (account) |
| `update_cart_item` | Change a quantity; 0 removes the line | change (account) |
| `clear_cart` | Empty the cart | change (account) |
| `list_addresses` | Your saved delivery addresses (label and short form) | read (account) |
| `set_delivery_address` | Choose which saved address is used | change (account) |
| `get_wallet_balance` | Your Dervi Wallet balance | read (account) |
| `preview_order` | The exact bill; orders nothing | read (account) |
| `create_checkout_link` | A link to Dervi's page where you place the order yourself, valid at most 10 minutes | creates a link (account) |
| `create_order_approval` | Sends the bill to the Dervi app on your phone, where you place the order with one tap or decline it; orders nothing itself | creates a request (account) |
| `get_order_approval` | Whether you approved the order in the Dervi app, and its order number | read (account) |
| `get_orders` | Your recent orders | read (account) |
| `track_order` | Status of one of your orders | read (account) |
| `reorder` | Put the items of an earlier order back in the cart; orders nothing | change (account) |
| `create_routine_draft` | Sets up your Dervi AI Agent to place an order on a schedule: a draft and a link to start it once in Dervi; orders nothing, takes no payment, cart unchanged | creates a draft (account) |
| `get_routines` | The orders your Dervi AI Agent places: schedule, next order, payment, last result | read (account) |

## Data and privacy

- **What is sent:** your requests to the tools (search words, item and order numbers, quantities, notes for the store or rider) go to Dervi's server mcp.dervi.pk, which asks the Dervi app's own API as you. Nothing is sent anywhere else.
- **What Claude receives:** products and prices, your cart, the bill, the label and short form of your saved addresses, your wallet balance and your orders. Never your phone number, the sign-in code, card details or your exact location.
- **What Dervi keeps:** the link between Claude and your Dervi account (deleted when you disconnect, or after 60 days without use) and a log of tool calls without tokens, codes or phone numbers, kept for 8 weeks. Dervi does not read your conversations.
- **Disconnect:** in Claude's connector settings. Dervi's side of the link ends when Claude revokes it, or by itself after 60 days without use; write to info@dervi.pk to have it ended at once.

Privacy policy: https://dervi.pk/privacy-policy/ · Terms: https://dervi.pk/terms-and-conditions/

Dervi is run by Gsm Player Pvt Ltd. It is not made or endorsed by Anthropic.
