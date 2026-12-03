# Free compact DOCX invoice templates for Xero

Six free `.docx` invoice templates for Xero's **custom DOCX branding themes**, plus a reference of every documented
Xero merge field and region. For anyone who wants Xero's older, compact invoice layout back: small type, tight line
item rows, a normal-size Amount Due, and an address that lines up with a window envelope.

The templates are built to Xero's documented DOCX rules (the `TableStart:LineItem` and `TableStart:TaxSubTotal`
regions, real `MERGEFIELD` codes, no conditional fields, well under 1 MB). They haven't been tested in every Xero
organisation, so **preview a draft invoice before you send one to a customer**.

Not affiliated with, endorsed by or sponsored by Xero. "Xero" is used only to say what the templates are for.

## The templates

| File | Paper | Envelope | Online payment link |
|---|---|---|---|
| [compact-invoice-a4.docx](templates/compact-invoice-a4.docx) | A4 | none | yes |
| [compact-invoice-a4-dl-window.docx](templates/compact-invoice-a4-dl-window.docx) | A4 | DL / C5 left window | yes |
| [compact-invoice-a4-no-pay-link.docx](templates/compact-invoice-a4-no-pay-link.docx) | A4 | none | no |
| [compact-invoice-letter.docx](templates/compact-invoice-letter.docx) | US Letter | none | yes |
| [compact-invoice-letter-10-window.docx](templates/compact-invoice-letter-10-window.docx) | US Letter | #10 window | yes |
| [compact-invoice-letter-no-pay-link.docx](templates/compact-invoice-letter-no-pay-link.docx) | US Letter | none | no |

"Online payment link" means the template contains `PaymentMessageAndUrl` and `PaymentImage`, the "view and pay
online" line and card logos. Use a `no-pay-link` file if you don't want that line on the PDF.

All six are invoices in the same Compact classic design with no logo. Open one in Word to add your logo (as an
inline picture, not a floating one) or change the wording.

## Upload one to Xero

1. Download a `.docx` from the table above (on GitHub, open the file and choose **Download raw file**).
2. In Xero, open your invoice settings (Business settings, then Invoice settings).
3. Under Branding themes, choose **New**, then **Custom .docx**, and name the theme.
4. Upload the file into the **Invoice** slot.
5. Open a draft invoice, pick the new theme and preview the PDF. Try one invoice with a single line and one with many
   lines.
6. Set the theme as the default, or pick it per contact. If you post invoices, print one on plain paper to check the
   window.

Menu names can differ a little between Xero regions and over time.

## Merge fields and regions

[FIELDS.md](FIELDS.md) lists every documented field and region for invoices, credit notes, purchase orders, quotes
and statements: which ones are in Xero's default template, which ones you can insert, and which ones have to sit
inside a repeating table row. It's generated from the same field list the templates are built from.

The short version of the rules that break most templates:

- Each value has to be a real merge field (`{ MERGEFIELD InvoiceNumber }` when you press Alt+F9), not «InvoiceNumber»
  typed as text.
- Invoices, quotes, credit notes and purchase orders need a `LineItem` region and a `TaxSubTotal` region; statements
  need a `Line` region. Each `TableStart` and its `TableEnd` go in the same table row.
- Xero doesn't support `SKIPIF` or `IF` fields, so an empty field still takes up its line.
- Put bank details and payment terms in a table cell. Xero's help says static text outside a table may be hidden.
- Keep the file under 1 MB, and avoid WordArt, ClipArt, animated GIFs, interlaced PNGs and embedded Excel objects.

The full one-page version, with a reason for each check and a print button:
[Xero DOCX template checklist](https://tools.museeb.tech/docx-invoice/xero-docx-template-checklist).

## Want your own logo, fonts and spacing?

These files come from [Invoice Themer](https://tools.museeb.tech/docx-invoice), a browser tool I built that generates
Xero DOCX templates. You set the logo, font, row spacing, column set, paper size and envelope window, see a live
preview, and download the file. Nothing is uploaded and there's no account.

- Free: the designer and the invoice template, as often as you like.
- Paid, one-time: $29 for the matching quote, credit note, purchase order and statement templates plus a payment
  advice slip for one business; $79 for the same with unlimited client brands (for bookkeepers).
  [Pricing](https://tools.museeb.tech/docx-invoice/pricing).

You don't need to pay for anything to use the six files here.

## Guides

- [Xero invoice template changed? Get the compact layout back](https://tools.museeb.tech/docx-invoice/xero-invoice-template-changed)
- [Xero DOCX template not working? Upload errors and fixes](https://tools.museeb.tech/docx-invoice/xero-docx-template-not-working)
- [Xero invoice line spacing: remove the gaps between line items](https://tools.museeb.tech/docx-invoice/xero-invoice-line-spacing)
- [Xero invoice Amount Due too big? How to make it normal size](https://tools.museeb.tech/docx-invoice/xero-invoice-amount-due-too-big)
- [Remove the "View and pay online" link from a Xero invoice](https://tools.museeb.tech/docx-invoice/xero-invoice-remove-view-online-link)
- [Add bank details and payment terms to a Xero invoice template](https://tools.museeb.tech/docx-invoice/xero-invoice-bank-details-payment-terms)
- [Xero window envelope invoice template](https://tools.museeb.tech/docx-invoice/xero-window-envelope-invoice-template)
- ["Tax Invoice" or "Invoice"? Setting the title](https://tools.museeb.tech/docx-invoice/xero-tax-invoice-vs-invoice-title)

## Problems

If Xero rejects one of these files or the PDF looks wrong, open an issue with the message Xero shows and your region
(AU, NZ, UK, US or other). Please leave out customer data.

## License

MIT. Use, change and share the templates, including for clients.
