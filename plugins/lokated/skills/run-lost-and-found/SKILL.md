---
name: run-lost-and-found
description: Run a hotel, venue or restaurant's lost and found with Lokated. Use when hotel staff ask what to pack or ship today, want to log a found item, look up or update an item, email a guest about an item, or answer guests' lost item reports.
---

# Run your lost and found with Lokated

This plugin adds Lokated's MCP server, `lokated`. Lokated runs lost and found for hotels, venues and restaurants:

- A **property** is a hotel, venue or restaurant. The person picks which properties the app can use when they sign in.
- An **item** is something staff found. Once the guest is known, Lokated emails the guest, and the guest chooses shipping and pays on Lokated's website.
- A **lost report** is a guest saying what they left behind. Staff confirm a found item as the match, or mark the report not found.

The hotel tools need the person signed in. The first call asks your app to sign them in. The connector works with the person's own permissions.

## 1. Find the property

Always call `list_businesses` first. If there are several properties and the person hasn't said which, ask. Never guess, and never invent an id: use the ids the tools return. If the property they mean isn't listed, tell them to reconnect Lokated and select the property.

Each property has a `plan` and `can_write`. On Free, `can_write` is false: the app can read items and the Today board, but can't log items, email guests or answer lost reports. Those need Lokated+. Tell the person that instead of trying.

## 2. See what needs doing

For a morning summary or "what do we need to pack today", call `get_today`. Tabs are `to_do` (ready to pack, UPS pickups to prepare, guests picking up), `waiting` (waiting on the guest), `with_ups` and `done` (returned this month).

To find an item, use `list_items` with a `status` or a `query` (guest, description or tracking number). Use `get_item` for everything about one item: the guest, the shipment, the history and messages with the guest.

## 3. Anything that emails a guest needs a yes first

These tools email a real guest right away. Show the person exactly what will happen and wait for a clear yes before each one:

- `create_item` with a guest email sends the guest the item found email.
- `update_item` that adds a guest email sends the same email.
- `create_item_message` sends the text you agreed. Show the person the exact message first. The guest's replies show up in `get_item`.
- `confirm_lost_report_match` tells the guest the property found the item and how to get the item back.
- `dismiss_lost_report` tells the guest the team looked and didn't find the item.

Call each one once. If a call fails or times out, check with `get_item` or `get_lost_report` before trying again, so the guest doesn't get two emails.

## 4. Log a found item

Collect the description (color, brand, size), the `item_type`, where and when the item was found, and who found the item. Add the property's own tag or bin number and the guest's details if the person has them. Confirm everything, then call `create_item`.

## 5. Answer lost reports

Use `list_lost_reports` to see what guests reported losing, and `get_lost_report` for one report with the found items Lokated thinks might match. A possible match is a suggestion. Call `confirm_lost_report_match` only once staff checked that the found item is the guest's. Call `dismiss_lost_report` only once staff looked and didn't find the item.

## 6. Who is signed in

`get_account` shows who is signed in and which permissions they gave the app.

## Privacy

Guest names, emails, phone numbers and addresses are personal data. Use them only for the item or report the person is working on, and don't repeat them beyond what's needed.
