# EAN Scan Queue

This page describes the local EAN scan queue in **3.2.0-BETA-11.5**.

The queue allows several products to be scanned without waiting for each product dialog to finish.

## How it works

- Every accepted barcode is placed in a queue for the current card and browser.
- Repeated scans of the same EAN are combined and increase its scan quantity.
- Known products can be processed automatically.
- Products requiring a category or name open the review dialog one after another.
- The current dialog shows how many active scans remain behind it.
- Every queue entry remembers the mode in which it was scanned: normal shopping, database fill, removal, inventory stock-in, stock-out, registration, or stock correction.

Repeated scans are combined only when both their EAN and scan mode match. The same EAN scanned once for normal shopping and once in database fill mode therefore remains two separate operations. Database-fill entries are processed before other active entries so the newly stored data can be used by later shopping scans.

The queue is stored in the browser's local storage. It is separate for each card identity and is not synchronized between devices. Product records in the optional [Home Assistant EAN product database](EAN-Product-Database) are stored centrally in a dedicated To-do list that you create yourself and reserve for EAN records. These records are synchronized between devices.

When scan transfer is enabled, unknown products are still resolved and confirmed on the sending card. Normal add scans are written to the separate [ISL transfer list](EAN-Transfer). A removal scan first changes the local source list; the transfer is released only afterward and adds the actually removed quantity to the target list. A retry of the same locally queued scan reuses its transfer ID and remembers an already-applied source removal so it is not deducted twice. Database-fill entries are never transferred.

The local scan queue and the ISL transfer queue are separate. When a receiving card is opened, consecutive transfers for the same product are combined into one target quantity update. Different products are written to the target list one after another so each Home Assistant update can be confirmed safely.

When script output is enabled, every accepted scan emits `scan_received` immediately. A scan waiting behind an open product dialog emits its lookup and result statuses only when that queue entry is processed. See [EAN script output](EAN-Script-Output#timing-and-the-local-queue).

## Review actions

When a product review dialog is open:

- **Add** confirms and adds the product.
- **Later** defers the current product and continues with the other active scans.
- **Discard** permanently removes only the current scan from the queue.

Clicking outside the dialog is disabled during queue processing, preventing an accidental tap from blocking later scans.

## Example workflow

Assume these products are scanned in order:

1. Pepsi — known
2. Unknown product A
3. Coca-Cola — known
4. Unknown product B

The card processes Pepsi, then opens Unknown A. Selecting **Later** continues to Coca-Cola and then Unknown B. After both unknown products have been deferred, the card shows:

```text
2 EAN scans are still waiting to be processed.

[Process now] [Later]
```

- **Process now** starts another pass over all deferred scans.
- **Later** closes the workflow and keeps those scans available in Admin Options.

## Refreshing the dashboard

Deferred scans remain stored after a dashboard reload, but the processing dialog does not open automatically.

A new scan is processed on its own and does not automatically reopen older deferred scans. If the same EAN is scanned again, its existing queue entry is reactivated and its quantity is increased.

## Admin Options

Admin Options displays the total number of pending scans and provides:

- **Process** — reactivate and process every pending scan.
- **Clear** — permanently remove the complete queue for this card and browser.

The status also shows separate counts for:

- Shopping list
- EAN database
- Removals
- Inventory bookings and corrections

Inventory mode also provides a **Scan queue** shortcut in its toolbar. When entries are waiting, the button shows their count in parentheses; it shows no count for an empty queue. The button opens a scrollable list showing each queued EAN, combined quantity, scan mode, and creation time. The same dialog provides Process and Clear actions and explicitly reports when the queue is empty.

Use **Discard** in the product review dialog when only one entry should be removed. Use **Clear** only when the complete local queue should be deleted.

## Input fields

The normal product name and quantity fields are cleared after a product is added, deferred, or discarded. During processing they temporarily display the EAN and combined scan quantity of the active queue entry.

After queue processing finishes, the card requests one final list refresh. This ensures that inventory stock changes are displayed after the temporary EAN filter has been cleared, even when an earlier Home Assistant update arrived while the scan was still being processed.

## Important limitations

- The queue belongs to one browser and card identity.
- Clearing browser storage removes the queue.
- The queue is not a replacement for the central EAN product database.
- Products with a learned category can be added automatically without a review dialog.
- Processing a deferred entry preserves its original scan mode.
- Only one visible card should process a particular scanner address at a time.
