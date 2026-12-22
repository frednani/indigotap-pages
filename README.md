# IndigoTap Pages

Website and customer pages for IndigoTap (NFC cards and QR codes for local businesses in and around Tarmstedt).

- `/` the IndigoTap website
- `/vorlage/` template page with fictional example data (Café Moorblick), includes the waiter-call demo
- `/tarmstedter-hof/` draft page for a pilot customer
- `/pizza-prince/` draft page for a pilot customer
- `/blankens-gasthof/` draft page for a pilot customer
- `/kul-essen/` draft page for a pilot customer
- `/brand/` logo files (SVG)

The customer pages are drafts built from public information. They are marked as drafts on the page itself and stay that way until the business has checked the data and agreed.

Each customer page is one HTML file. Customer data lives in the `var CLIENT = { ... }` block at the top of the script. To add a customer, copy `vorlage/` to a new folder and change that block.

This repository is public. Do not commit price lists, contracts, customer contact details or print files that are not meant to be public.
