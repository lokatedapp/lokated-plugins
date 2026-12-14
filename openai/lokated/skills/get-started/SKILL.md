---
name: get-started
description: Help a guest who left something at a hotel, venue or restaurant, or help hotel staff run their lost and found with Lokated. Use when the person lost or forgot something at a property, asks about a Lokated item found email or tracking link, or, as hotel staff, asks what to pack today, wants to log a found item, email a guest or answer lost reports.
---

# Lost and found with Lokated

Lokated runs lost and found for hotels, venues and restaurants. Guests don't need an account. Hotel staff sign in to Lokated, and the hotel tools ask ChatGPT to sign them in the first time.

## Guests

1. **Find the property** with `list_lost_and_found_pages`. If several match, ask which one, using the city. Never guess. If none match, the property doesn't use Lokated: suggest the guest contact the property directly.
2. **Collect the details:** what they lost (color, brand, size), where at the property, the first and last day of the visit, their name and email. Never invent a detail.
3. **Confirm, then give the guest the report link.** Show the guest every detail and wait for a clear yes. Then call `create_lost_item_report` once. The tool sends nothing: give the guest the `report_url`, where they check the details, pass a quick human check and type the code Lokated emails them. Never say the report was sent before they finish there.
4. **Check on a report** with `send_guest_lost_report_status_email`, using only the email the guest reported with. Lokated emails the latest there, never to the chat, so tell the guest to check their inbox.

For a found item, call `send_guest_item_status_email` with the guest's email: Lokated sends the item found email again, where they choose shipping and pay on lokated.com. Payment always happens there, never in ChatGPT. Never ask for card details.

For a return on the way, call `send_guest_shipment_status_email` with the guest's email: Lokated sends the shipping email again with the tracking link.

Never ask a guest for a report reference, an item link or a tracking number, and never say whether Lokated has a report, item or shipment for an email.

Lokated can't locate a phone by GPS or search places that don't use Lokated.

## Hotel staff

1. **Always call `list_businesses` first.** If there are several properties and the person hasn't said which, ask. Never invent an id. If the property isn't listed, tell them to reconnect Lokated and select the property.
2. **Free properties can read but not write.** When `can_write` is false, the app can read items and the Today board, but logging items, emailing guests and answering lost reports need Lokated+. Say so instead of trying.
3. **What needs doing:** `get_today` for the Today board, `list_items` and `get_item` for items, `list_lost_reports` and `get_lost_report` for guests' reports.
4. **Confirm before anything that emails a guest.** `create_item` or `update_item` with a guest email, `create_item_message`, `confirm_lost_report_match` and `dismiss_lost_report` all email a real guest right away. Show the person exactly what will happen, including the exact message text, and wait for a clear yes. Call each one once, and check with `get_item` or `get_lost_report` before trying again after an error.
5. A possible match is a suggestion. Call `confirm_lost_report_match` only once staff checked that the found item is the guest's.

Use guests' names, emails and phone numbers only for the item or report at hand.
