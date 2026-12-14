---
name: lost-something
description: Help a guest who left something behind at a hotel, venue or restaurant that uses Lokated. Use when the person says they lost or forgot something at a hotel, venue or restaurant, asks whether a property found their item, shares a link from a Lokated item found email, or asks where their returned package is.
---

# Find something you left behind, with Lokated

This plugin adds Lokated's MCP server, `lokated`. Lokated runs lost and found for hotels, venues and restaurants. The guest tools work without signing in: `list_lost_and_found_pages`, `create_lost_item_report`, `send_guest_lost_report_status_email`, `send_guest_item_status_email` and `send_guest_shipment_status_email`.

Lokated can't search for a lost phone by GPS, call a property or search places that don't use Lokated. When a property isn't on Lokated, say so and suggest the guest contact the property directly.

## 1. Find the property

Call `list_lost_and_found_pages` with the property's name as the guest said the name. If several match, ask the guest which one, using the city. Never guess. If none match, the property doesn't take lost item reports through Lokated.

## 2. Collect the details

Ask the guest for:

- What they lost: color, brand, size and anything that makes the item easy to recognize.
- Where at the property, ideally one of the property's `where_options`, and a room, table or seat number if they know one.
- The first and last day of the visit.
- Their name and email. Lokated sends a code to this email when they send the report, and the property replies there. A phone number is optional.

Never invent a detail the guest didn't give you.

## 3. Confirm, then give the guest the report link

Show the guest the property and every detail, and wait for a clear yes. Then call `create_lost_item_report` once. The tool sends nothing: the result is a `report_url`, the property's lost and found page with the form filled in. Give the guest that link. On the page they check the details, pass a quick human check and type the code Lokated emails them, which sends the report to the property's team. Never say the report was sent before the guest finishes there.

## 4. Check on a report

When the guest asks whether the property found the item, ask for the email they reported with and call `send_guest_lost_report_status_email`. Lokated emails the latest there, never to the chat. Tell the guest to check their inbox, and never say whether Lokated has a report for that email.

## A found item

When the guest asks about an item a property found for them, ask for their email and call `send_guest_item_status_email`. Lokated sends the item found email again, where they choose shipping and pay on Lokated's website. Payment always happens there. Never ask for card details in the chat.

## A return on the way

When the guest asks where a returned item is, ask for their email and call `send_guest_shipment_status_email`. Lokated sends the shipping email again with the tracking link.

Never ask a guest for a report reference, an item link or a tracking number.

## Privacy

The guest's name, email and phone number are personal data. Use them only for the report the guest asked for, and don't repeat them back beyond what's needed to confirm.
