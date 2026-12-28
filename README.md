# Wow! Eats MCP Server

Order from Wow! Eats, the ordering app of Wow! Momo Foods (the company behind Wow! Momo), in your AI assistant: momos, Indo-Chinese and Asian, fried and grilled chicken, burgers, kulfi and desserts from **Wow! Momo, Wow! China, Wow! Chicken, Wow! Kulfi and Drip! Burgers**. Breakfast, lunch, evening snacks, dinner or a late-night craving: some outlets open from 8 am and some round the clock (hours vary by outlet, brand and order type).

**Connector URL:** `https://app.wewowtech.com/mcp`

## What you can do

- 📍 **Find brands near you**: delivery to your address, or an outlet for pickup (takeaway) or dine-in. Brands, menus and order types vary by location and outlet: not every outlet offers all three.
- 📒 **Browse and search menus**: categories, dishes, prices, veg or non-veg, sizes and add-ons, and your recently ordered items; when you search for a dish, the ones you've ordered before come first. Describe a craving ("something spicy and crispy", "a sweet treat", "snacks for friends") and get dishes from every brand near you, with why each fits.
- ⭐ **Suggestions that fit you**: what you usually order and the flavours you lean to, from your past Wow! Eats orders. What you ask for now always comes first.
- 🛒 **Build your cart**: customise items, apply coupons, use your Wow! Wallet, add delivery instructions, and see the bill.
- 💳 **Pay by UPI**: scan the QR in the chat with any UPI app, or open the payment link on your phone. No cash on delivery.
- 🚚 **Track your order** live, and see the delivery OTP once your food is on its way.
- 🎁 **Wow! Rewards and Wow! Wallet**: cashback to your wallet, freebies and your birthday treat; check your balance, transactions and offers, and add money to your wallet.
- 🔁 **Order again, rate your order and get your invoice.**

In assistants that support in-chat apps (Claude, ChatGPT, Grok), menus, the cart, payment, order tracking, your wallet and your rewards appear as interactive views (see [In the chat](#in-the-chat)).

## Sign in

You sign in on the Wow! Eats sign-in page that opens in your browser. It first shows which assistant is asking, what it will be able to do with your account and what it never gets; tap **Agree and continue**, then enter your Wow! Eats mobile number and an OTP. The assistant never sees your OTP, your phone number or your account tokens.

> ⚠️ Never type your OTP, card details or UPI PIN into a chat. Wow! Eats will never ask for them there.
>
> 🔒 Before you enter your number, check that the address bar shows `https://app.wewowtech.com`. That is the only address of the Wow! Eats sign-in and payment pages.

The sign-in page names the application asking for access. Your number stays connected to one account of each assistant: connecting Wow! Eats on another account of the same assistant (say, a second Claude account) with the same number signs the first one out, and your cart moves over with you. Didn't get the OTP? Tap **Resend OTP** once the countdown ends. A wrong OTP tells you how many tries are left. An application that isn't on the list below gets an error page instead of the sign-in. Once the OTP is verified, you're sent back to your assistant.

## Supported applications

Sign-in works only for applications whose OAuth redirect URI is allowlisted:

| Application | Redirect URI |
|---|---|
| Claude | `https://claude.ai/api/mcp/auth_callback` |
| Claude Desktop | `claude://claude.ai/settings/connectors` |
| ChatGPT | `https://chatgpt.com/connector_platform_oauth_redirect` |
| Muse (app and WhatsApp) | `https://agent.meta.ai/api/hatch/oauth/callback` |
| Grok (grok.com) | `https://grok.com/connectors-oauth-exchange-code/` |
| Visual Studio Code | `https://vscode.dev/redirect` |
| Visual Studio Code Insiders | `https://insiders.vscode.dev/redirect` |
| Cursor | `cursor://anysphere.cursor-mcp/oauth/callback` |
| Cursor Cloud Agents | `https://www.cursor.com/agents/mcp/oauth/callback` |
| Postman | `https://oauth.pstmn.io/v1/callback` |
| Gemini (custom connector) | `https://oauth-redirect.googleusercontent.com/r/…`, set by Google for each connector |
| Applications on your own computer (Claude Code, Gemini CLI, `mcp-remote`, LM Studio, MCP Inspector, …) | `http://localhost`, `http://127.0.0.1` or `http://[::1]`, any port and path |

The sign-in page always tells you which application is asking for access. Need another application? Email developers@wowmomo.com with the application's name and its OAuth redirect URI.

## Installation

### Claude

Add it as a custom connector (Claude plans with custom connectors):
1. Open Claude → **Settings → Connectors → Add custom connector**
2. Name: `Wow! Eats`, URL: `https://app.wewowtech.com/mcp`
3. Connect, agree on the Wow! Eats page, then sign in with your mobile number and OTP

### Claude Desktop (manual configuration)

Settings → Developer → Edit Config, then add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "woweats": {
      "command": "npx",
      "args": ["mcp-remote", "https://app.wewowtech.com/mcp"]
    }
  }
}
```

Restart Claude Desktop; sign-in opens in your browser.

### ChatGPT

Add it as a custom app (ChatGPT plans that allow developer mode):
1. Open ChatGPT → **Settings → Apps → Advanced settings** and turn on **Developer mode**
2. **Create app**: name `Wow! Eats`, URL `https://app.wewowtech.com/mcp`, authentication **OAuth**
3. Connect, agree on the Wow! Eats page, then sign in with your mobile number and OTP

Then mention Wow! Eats in any chat, for example *"Order momos from Wow! Eats"*.

### Muse

In WhatsApp or the Muse app, ask Muse to connect a custom connector: *"Connect the MCP server `https://app.wewowtech.com/mcp` with OAuth"*. Open the connect link Muse sends, agree on the Wow! Eats page and sign in with your mobile number and OTP, then ask, for example *"Order momos from Wow! Eats"*. Muse shows results in its own style; in WhatsApp, payment and tracking open as links.

### Claude Code

```bash
claude mcp add --transport http woweats https://app.wewowtech.com/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Gemini

Add a custom connector in Gemini with the URL `https://app.wewowtech.com/mcp`, leaving the client ID and client secret empty (Gemini registers itself). Connect, agree on the Wow! Eats page and sign in with your mobile number and OTP, then ask Gemini, for example *"Order momos from Wow! Eats"*. Gemini shows results as text; payment, tracking and your address and profile pages open as links.

### Grok

On grok.com, go to **Connectors → New Connector → Custom**, enter `https://app.wewowtech.com/mcp`, then agree on the Wow! Eats page and sign in with your mobile number and OTP. Then ask, for example *"Order momos from Wow! Eats"*.

### Gemini CLI

```bash
gemini mcp add --transport http woweats https://app.wewowtech.com/mcp
```

Or add to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "woweats": {
      "httpUrl": "https://app.wewowtech.com/mcp"
    }
  }
}
```

Then start `gemini`, run `/mcp auth woweats` and sign in in the browser that opens. `/mcp list` shows Wow! Eats and its tools. Gemini CLI runs in a terminal, so you get text replies instead of the in-chat cards; links in them (payment, address, profile) open in your browser.

### Visual Studio Code

**[Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode:mcp/install?%7B%22type%22%3A%22http%22%2C%22name%22%3A%22woweats%22%2C%22url%22%3A%22https%3A%2F%2Fapp.wewowtech.com%2Fmcp%22%7D)**

Or add to your `mcp.json`:

```json
{
  "servers": {
    "woweats": {
      "type": "http",
      "url": "https://app.wewowtech.com/mcp"
    }
  }
}
```

### Cursor

**[Install in Cursor](https://cursor.com/en-US/install-mcp?name=woweats&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHBzOi8vYXBwLndld293dGVjaC5jb20vbWNwIn0%3D)**

Or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "woweats": {
      "type": "http",
      "url": "https://app.wewowtech.com/mcp"
    }
  }
}
```

### LM Studio

Integrations → **+ Install → Edit mcp.json**:

```json
{
  "mcpServers": {
    "woweats": { "url": "https://app.wewowtech.com/mcp" }
  }
}
```

Use a model that supports tool calling. LM Studio shows results as text (no in-chat views).

### Other MCP clients

Any client that supports remote MCP servers over Streamable HTTP with OAuth 2.1 (authorization code with PKCE) can connect to `https://app.wewowtech.com/mcp`, as long as its redirect URI is allowlisted (above).

## In the chat

In assistants that support in-chat apps (Claude, ChatGPT, Grok), Wow! Eats shows these views in the conversation. Everything you tap there goes through your assistant, which still confirms with you before ordering or paying. Other assistants show the same information as text. Every card and Wow! Eats page has a switch at the top for **Auto** (light by day, dark at night), Light, Dark or System (as your assistant or device is set); Auto is the default, and your choice is remembered for that assistant, on every card and next time too. On festivals and through the seasons, the cards and the Wow! Eats pages wear a festive look that moves from dawn to dusk to night; payment screens stay plain. The longer ones (menu, cart, orders, tracking, wallet, rewards, addresses, profile) have **Full screen** at the top where your assistant offers it.

**Menus**: dishes with photos, prices and veg or non-veg marks (only vegetarian dishes get the veg mark; egg counts as non-veg, and a dish whose type isn't known shows no mark). Filter by veg, non-veg or spicy (on search results, the filters you asked for are shown and you can change them), customise, and add straight to your cart. When you search, dishes you've ordered before come first, marked *Ordered before*.

Dishes already in your cart show how many with − and +. For a dish you customised, + asks whether to repeat your last choices or choose again.

**Options**: pick sizes, extras and add-ons before adding an item.

**Combos**: a combo comes with a dish in each of its main groups, at the combo's price. Swap any of them for another from the same group (the price moves by the difference shown), and add the optional extras if you like. Where a dish in the combo has extras of its own (a dip, or how it's cooked), tap **Add extras** under it to add them to that dish too, at their price, or just ask your assistant. In the cart, the combo shows its dishes; tap them to change them. Your assistant can do the same if you ask: it tells you what the combo comes with and asks whether to change anything.

Ask for combos by what's in them ("a combo with noodles", "a combo with a sweet and a drink"), and the assistant finds them and says what each comes with. When the dishes in your cart would cost less as a combo, the cart says so under "Make it a combo"; tap Switch, or ask your assistant, to swap them for the combo in one go. Nothing changes until you say so.

**Cart**: each brand's delivery, item problems, savings, offers, your Wow! Wallet and the amount to pay. Items from different outlets come as separate shipments, each delivered on its own; you pay once for all of them. When the assistant shows a cart you've already seen and nothing in it has changed, it shows as one line with the amount to pay; tap *Show cart* to see all of it.

Items that aren't available any more are greyed out with the reason; tap **Remove all unavailable items** (or just ask your assistant) to take them all out at once.

**Pay**: scan the UPI QR with another phone, or tap to pay on this one, before the countdown ends. It updates by itself once you've paid, and lets your assistant know, which then confirms your order or top-up.

If your assistant shows no QR, open the payment link it gives you: the Wow! Eats payment page opens your UPI app, or shows the QR.

**Your orders**: your recent orders, grouped by when you placed them, with their brands, items, total and status, and the dish you order most. Filter by delivery, pickup or dine-in and load more. Each order has **Reorder** (orders the same again), and as they apply **Track**, **Details** and **Invoice**. No address, phone number or payment details are shown.

**Track**: live status, the rider and arrival time, how far the rider has come and has to go (and when they're nearby), a **Track on map** button for a live map of your rider, and the delivery OTP to give your rider. It refreshes by itself.

**Track on map** opens a live map of your delivery: the outlet, your delivery location and your rider moving along the road, with the arrival time and how far there is to go. Before your order is picked up, it shows roughly where your rider is and that they're on their way to the outlet to pick it up. The link works only for that delivery, and stops once it is delivered. When your rider is almost at your door, it shows a circle round your delivery location instead. If your rider can't continue, the map stops showing them and says a new rider is being found, until the new one appears.

An order in several shipments is tracked shipment by shipment, each with its own order ID, rider, arrival time and delivery OTP.

If an order (or part of it) was cancelled and refunded, asking about the refund, or tracking the order, shows the refund. When you paid partly from your Wow! Wallet and partly by UPI or card, you see how you paid and where each part goes back: the amount, its status and date, and for UPI or card the RRN to quote to your bank once the bank has given one, with the total, how much is refunded and how much is on its way.

**Wallet**: your balance and what it's made of (recharge, cashback, bonus), anything expiring soon and your latest transactions. Pick or enter an amount and tap Add money: your assistant confirms it and shows the UPI payment.

**Rewards**: your tier, how many orders until your next freebie, freebies ready to use (tap Show freebie items to see what you can pick), your birthday treat on your birthday, and your tier's benefits. Order now takes you to the menu.

**Your profile**: your name, mobile number and email partly hidden, your tier badge, freebies ready, how many orders until your next freebie and the cashback you've earned, with your wallet, birthday and anniversary. Tap the pencil to change your details on the Wow! Eats page: your assistant never sees what you type there, and your mobile number stays the same.

**Delivery addresses**: pick a saved address (partly hidden), or add or change one. You set the pin on your door and type the flat or house number on the Wow! Eats page; before that, only the area is asked (in the address picker, or by the assistant). **Change** and **+ Add a new address** in the picker open the Wow! Eats page straight away.

### Confirm it's you

Pages with your details (your profile, your addresses, your invoice and the map of your delivery) open only after you confirm it's you, whether you open them from a button on a card or from a link in the chat. The assistant never sees what's on those pages, and a link in the chat opens nothing until you confirm.

- **The first time,** tap **Send code**: Wow! Eats texts a one-time code to the mobile number on your account (the SMS is the one you get when you sign in). Type it on that page.
- **Then you can add a passkey** for Wow! Eats on that device, so that next time you confirm with your fingerprint, face or screen lock instead of waiting for an SMS. Your fingerprint or face never leaves your device; Wow! Eats keeps only a key that can check it was you. You can skip it.
- **Every time after that,** tap **Continue with passkey**, or get a new code by SMS.
- **Lost a device?** Open your profile page and tap **Remove my passkeys** (you confirm it's you first). Your next link asks for an SMS code again.
- **Type the code only on the Wow! Eats page.** Never share it with anyone, including your assistant or a chat; Wow! Eats will never ask you for it there.
- After a few wrong tries, your links pause for a while, and you'll need to confirm it's you again. You can always use the Wow! Eats app or woweats.co.in.
- If your assistant shows no cards, it gives you the link in the chat instead.

Want to know how the wallet or rewards work (balance types, expiry, tiers, freebies)? Just ask your assistant: it answers from the same FAQs and terms the Wow! Eats app shows.

The views fit your screen, on a phone as on a computer.

## Try it

Quick actions appear in assistants that show prompts: *Order food, Plan a party or a date, Track my order, Order again, Use my rewards, Rate my order, View my cart, My account, Today's offers, My wallet, Get my invoice, Help with an order.*

Or just ask:

- "I'm craving momos, deliver to my home"
- "Any dumplings near me?" (momos are dumplings)
- "What can I get for breakfast right now?"
- "Something Chinese for dinner, spicy and non-veg under ₹300"
- "What can I get from Wow! Chicken for pickup near Koramangala?"
- "Add a Kesar Pista kulfi falooda to my cart"
- "Order what I had last Friday"
- "Do I have a freebie? Apply the best offer to my cart"
- "Where is my order?"
- "Add ₹500 to my Wow! Wallet"
- "How close am I to my next freebie?" / "Why can't I use my bonus balance on this order?"
- "Rate my last order 5 stars" / "Send me the invoice for my last order"
- "Where is the refund for my cancelled order? Give me the RRN"
- "How do I contact Wow! Eats support?"

## How a request goes

Some requests take a few steps, such as ordering for delivery or adding money to your wallet. Here is how your assistant goes about each one; it still asks you before it orders, pays, cancels or changes anything.

### Order

**Order for delivery**
> "I'm craving momos, deliver to my home"

Your address → Brands that deliver there → Your usual or the menu → Options and cart → Offers and wallet → Check the order → Pay with UPI → Track it

**Order for pickup or dine-in**
> "What can I get from Wow! Chicken for pickup near Koramangala?"

Pick an outlet near you → Its brands and menu → Cart → Check the order → Pay with UPI → Directions to the outlet, if you ask

**Plan a party or a date**
> "Plan dinner for 12 at my place on Saturday, mostly veg, two kids coming"

A few questions (how and where, veg or non-veg, spice, foods to avoid, budget; for a party how many people and, if you like, ages) → Brands available now → Dishes chosen across brands (party packs first for a party) → One cart with the best coupon → You review and change it → Pay with UPI

Foods to avoid are matched on dish names and descriptions only; with a severe allergy, check with the outlet.

**Find food for a craving**
> "I want something spicy and crispy, not too expensive"

Your location → Brands available now → Dishes that fit, with why → Narrow it down → Options and cart

**Order again**
> "Order what I had last Friday"

Your past orders → Where it goes → Add it to the cart → Check the order → Pay with UPI

### Save

**Use a freebie or your birthday treat**
> "Do I have a freebie? Add it to my order"

Your rewards → Freebie items → Add it to the cart (or apply the birthday coupon)

**Apply the best offer**
> "Apply the best offer to my cart"

Offers for your cart → Apply one → What you pay and save

### Wallet and payments

**Add money to your wallet**
> "Add ₹500 to my Wow! Wallet"

Your balance and limits → Confirm the amount → Pay with UPI → Money added

In the wallet view, pick or enter the amount and tap Add money: the same steps follow.

**Cancel a payment before paying**
> "Cancel that, I don't want to pay now"

Check it isn't paid → You confirm → Cancelled, nothing charged (already paid? Then the order or top-up goes ahead)

### Your orders

**See what you spent**
> "How much did I spend on momos this month?"

Your orders in that period → Spend, savings, charges, taxes and refunds, by brand or dish if you asked

**Track an order**
> "Where is my order?"

Your latest order → Status, rider, ETA and delivery OTP

**Answer an order confirmation**
> "Go ahead with what's available"

What was confirmed → Your answer: go ahead with it, or cancel the order

**Get help with an order**
> "Something was missing from my order"

Your order → What you paid and any refund, with its bank reference (RRN) → What applies → Customer support, with your order ID

**Rate an order**
> "Rate my last order 5 stars"

Your delivered order → Stars and what you liked → Sent

Once an order is delivered or served, the assistant asks once whether you'd like to rate it. It's optional: say no and it carries on.

**Get your invoice**
> "Send me the invoice for my last order"

Your order → an invoice card with **Open invoice**: it opens the invoice in your browser until the date shown. The invoice has your name and address, so the assistant never gets its link and won't paste it in the chat. If your assistant shows no card, it gives you the link in the chat instead, which opens only after you [confirm it's you](#confirm-its-you).

**Save a new delivery address**
> "Save my office address in Cyber City"

Find the place → Flat or house number → Read it back → Saved

## Good to know

- **Directions for pickup and dine-in:** ask how to get to the outlet and the assistant gives you a maps link with the outlet as the destination. Your maps app starts from wherever you are; your location never goes to Wow! Eats or the assistant.
- **Brands and order types vary by location:** the assistant first checks which brands serve your address or outlet, even when you start by naming a dish, and fetches the menu again when you change the address or order type. If nothing delivers to you, it can check pickup or dine-in at outlets nearby, and the reverse. Each brand at an outlet has its own hours for delivery, pickup and dine-in; if a brand is closed, the assistant tells you when it opens. Orders are placed for now: you can't schedule one for later.
- **UPI, after your wallet:** your Wow! Wallet balance usable on the order comes off first (turn it on in the cart); the rest is paid by UPI before the QR expires (the payment view shows a countdown). When the wallet covers it all, there is nothing to pay by UPI. If you change your mind before paying, ask the assistant to cancel the payment; nothing is charged. If you had already paid, your order or top-up simply goes ahead. If the cancel doesn't go through, just don't pay: the payment ends by itself when the countdown runs out.
- **You pay what the cart says:** the amount is always the cart's, after offers, coupons and your wallet; the assistant can't place an order for less.
- **One payment, several deliveries:** items from different outlets arrive as separate shipments, each with its own order ID and delivery OTP, all paid together. You get one invoice for the order.
- **Confirm before ordering:** the assistant asks you to confirm the amount and address before placing an order.
- **A pause after many tries:** placing orders, adding money and cancelling payments can each be tried only a limited number of times in a short time. If you reach it, the assistant says so; try again in a little while, or use the Wow! Eats app.
- **Placed means confirmed:** your order counts as placed, or your top-up as added, only once Wow! Eats confirms the payment; until then the assistant tells you it's still waiting.
- **Your cart is per assistant:** each AI application you connect keeps its own cart, separate from the Wow! Eats app.
- **Privacy acknowledgement first:** as in the Wow! Eats app, you are asked to read and accept the Wow! Eats data privacy acknowledgement (Digital Personal Data Protection Act) before the assistant can do anything for you, and again when it is updated. The assistant shows a card or gives you a link that opens a Wow! Eats page to accept it on, and carries on once you have; the assistant can't accept it for you. You can also accept it in the Wow! Eats app or at woweats.co.in, then carry on in the chat. If you've already accepted it there, you aren't asked again.
- **Your details stay private:** your name, email, phone number and saved addresses reach the assistant masked (for example `V****** T*****`, `********3210`). If you ask to see them in full, the assistant first offers your Wow! Eats profile or address page, where they're shown without passing through the chat; only if you still want them in the chat does it give you the privacy policy, terms of service and information security links, and shows them after you say you agree. Where the assistant shows the address picker, **Show full address** opens the chosen address in full on your Wow! Eats page, where you can also change it; the assistant can't see it.
- **Disconnecting:** remove the connector in your assistant's settings to stop it using Wow! Eats; you can connect and sign in again at any time. Signing in again in the same assistant replaces your earlier connection there, and your cart stays. Signing out of the Wow! Eats app or website doesn't disconnect your assistant.

## Your data

- The assistant gets only what it needs for your request: menus, your cart, orders, wallet and rewards, and, to suggest food, what you usually order. Your name, email, phone number and saved addresses reach it masked.
- Don't type personal details (name, email, address) into the chat: the assistant can't take them and asks you to use the Wow! Eats page it links instead. Your phone number can't be changed there; it's how you sign in.
- Wow! Eats never sees your chats. The AI application you use handles your conversation under its own privacy policy.
- No card details, UPI PIN or OTPs pass through the assistant. You pay in your own UPI app.
- The payment page shows only the amount and the UPI QR, never your name, number or address, and stops working once the payment expires or is cancelled.
- The sign-in and payment pages open only over HTTPS and load nothing from other websites.
- Wow! Eats keeps your sign-in encrypted until you disconnect or sign in again, and for at most 30 days after you last use it; nothing is used for advertising. Remove the connector at any time to stop access.
- Details: [Privacy policy](https://woweats.co.in/legal/privacy-policy) · [Terms of service](https://woweats.co.in/legal/terms-and-conditions) · [Information security](https://woweats.co.in/legal/information-security)

## Developers

Building apps or services on top of the Wow! Eats MCP server isn't offered right now (see [Disclaimer](#disclaimer)). To discuss an integration, email developers@wowmomo.com.

## Support and policies

- Website: https://woweats.co.in
- Customer support: +91 98361 98361 · crmsupport@wowmomo.com
- Adding an AI application: developers@wowmomo.com
- Privacy policy: https://woweats.co.in/legal/privacy-policy
- Information security: https://woweats.co.in/legal/information-security
- Terms of service: https://woweats.co.in/legal/terms-and-conditions

## Disclaimer

- The connector is for personal use with your own Wow! Eats account. Building apps or services on top of the Wow! Eats MCP server isn't allowed right now; to discuss an integration, email developers@wowmomo.com and tell us what you're building.
- AI assistants can make mistakes. Check the items, amount and delivery address before you confirm an order or a payment. Your order confirmation and the Wow! Eats app are the record of what you ordered and paid.
- Menus, prices, offers, availability and delivery times come from Wow! Eats when you ask, and can change before you order.
- Your conversation is handled by the AI application you use, under its own terms and privacy policy. Wow! Eats receives only the requests the assistant makes on your behalf.
- **Keep your details to yourself.** Wow! Eats will never ask you for an SMS code or your mobile number in a chat. Never share codes, links or personal details in a chat or with anyone; type them only on the Wow! Eats page that asks for them.
- To the extent permitted by law, WOW MOMO FOODS PRIVATE LIMITED is not responsible for any loss or harm arising from information you choose to share with an AI application or anyone else, or from actions an AI application takes for you.
- Ordering through an AI assistant is subject to the Wow! Eats [Terms of Service](https://woweats.co.in/legal/terms-and-conditions) and [Privacy Policy](https://woweats.co.in/legal/privacy-policy).
