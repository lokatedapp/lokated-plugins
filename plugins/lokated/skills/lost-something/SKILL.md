---
name: lost-something
description: Help a guest who left something behind at a hotel, venue or restaurant that uses Lokated. Use when the person says they lost or forgot something at a hotel, venue or restaurant, asks whether a property found their item, shares a link from a Lokated item found email, or asks where their returned package is.
---

# Find something you left behind, with Lokated

This plugin adds Lokated's MCP server, `lokated`. Lokated runs lost and found for hotels, venues and restaurants. The guest tools work without signing in: `find_lost_and_found`, `report_lost_item`, `confirm_lost_report`, `get_lost_report_status`, `get_item_status` and `get_shipment_status`.

Lokated can't search for a lost phone by GPS, call a property or search places that don't use Lokated. When a property isn't on Lokated, say so and suggest the guest contact the property directly.

## 1. Find the property

Call `find_lost_and_found` with the property's name as the guest said the name. If several match, ask the guest which one, using the city. Never guess. If none match, the property doesn't take lost item reports through Lokated.

## 2. Collect the details

Ask the guest for:

- What they lost: color, brand, size and anything that makes the item easy to recognize.
- Where at the property, ideally one of the property's `where_options`, and a room, table or seat number if they know one.
- The first and last day of the visit.
- Their name and email. Lokated sends a code to this email, and the property replies there. A phone number is optional.

Never invent a detail the guest didn't give you.

## 3. Confirm, then report

Show the guest the property and every detail, and wait for a clear yes. Then call `report_lost_item` once. Lokated emails the guest a 6 digit code. The report doesn't reach the property until the code is confirmed.

## 4. Confirm the code

Ask the guest for the code from the email. Never guess a code. Call `confirm_lost_report` with the `report_id` and the code. This sends the report to the property's team. Keep the returned `status_token`: `get_lost_report_status` needs the token, which works for 90 days. Give the guest the report's `reference`.

## 5. Check on a report

When the guest asks whether the property found the item, call `get_lost_report_status` with the `status_token`. Say only what the status says. Never say the item was found until the status says so.

## An item found email

When the guest shares the link from an item found email, which looks like `lokated.com/items/ITEM_ID/guests/GUEST_ID/...`, call `get_item_status`. While the item waits on the guest, the result has a `checkout_url`. Give the guest that link: they choose shipping and pay on lokated.com. Payment always happens there. Never ask for card details in the chat.

## A tracking link

When the guest shares a tracking link like `lokated.com/track/abc123def456`, call `get_shipment_status` with the 12 character confirmation number at the end. Tell the guest where the package is.

## Privacy

The guest's name, email and phone number are personal data. Use them only for the report the guest asked for, and don't repeat them back beyond what's needed to confirm.
