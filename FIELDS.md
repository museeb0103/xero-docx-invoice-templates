# Xero DOCX merge fields and regions

Generated from the field registry behind [Invoice Themer](https://tools.museeb.tech/docx-invoice). Readable web version:
[Xero invoice template merge fields](https://tools.museeb.tech/docx-invoice/xero-invoice-template-merge-fields).

**How to read the tables.** For each document type, **default** means the field is in the template Xero lets you
download, **insert** means Xero's help lists it as a field you can add, and a blank cell means it isn't documented for
that document type. Merge field names aren't case-sensitive. In Word, press Alt+F9 (Option+F9 on a Mac) to see field
codes such as `{ MERGEFIELD InvoiceNumber }`.

**Where this comes from.** Xero's DOCX help articles, read through the Wayback Machine because the current help site
renders with JavaScript, and Xero's own sample templates. Xero hasn't changed DOCX themes in years ("no plans to develop
DOCX further", Product Ideas 51245914), but it can change what it accepts at any time: preview a draft invoice after you
upload. Not affiliated with, endorsed by or sponsored by Xero.

## Required regions

A region is a table row that Xero repeats once per item. The row starts with `{ MERGEFIELD TableStart:<Name> }` and
ends with `{ MERGEFIELD TableEnd:<Name> }`, both in the same row. Xero refuses an upload when a required region is
missing.

| Document type | Required regions |
|---|---|
| Invoice | `LineItem`, `TaxSubTotal` |
| Credit note | `LineItem`, `TaxSubTotal` |
| Purchase order | `LineItem`, `TaxSubTotal` |
| Quote | `LineItem`, `TaxSubTotal` |
| Statement | `Line` |

## All regions

| Region | What it repeats | Invoice | Credit note | Purchase order | Quote | Statement |
|---|---|---|---|---|---|---|
| `LineItem` | One table row per line item | default | default | default | default |  |
| `TaxSubTotal` | One row per tax component | default | default | default | default |  |
| `Line` | One row per statement line |  |  |  |  | default |
| `TaxSubTotalByTaxRate` | Alternative tax summary region | insert | insert | insert | insert |  |
| `TaxSubTotalByTaxRateExcludingZero` | Alternative tax summary region | insert | insert | insert | insert |  |
| `TaxSubTotalByComponent` | Alternative tax summary region | insert | insert | insert | insert |  |
| `TaxSubTotalByComponentExcludingZero` | Alternative tax summary region | insert | insert | insert | insert |  |
| `TaxItem` | Alternative tax summary region | insert | insert | insert | insert |  |
| `TaxItemByComponent` | Alternative tax summary region | insert | insert | insert | insert |  |
| `TaxItemByTaxRate` | Alternative tax summary region | insert | insert | insert | insert |  |

## Header and document

| Field | What it prints | Invoice | Credit note | Purchase order | Quote | Statement | Row |
|---|---|---|---|---|---|---|---|
| `InvoiceTitle` | Title of the document (the branding theme's title) | default | default | default | default | default |  |
| `InvoiceNumber` | Document number (e.g. INV-002) | default | default | default | default |  |  |
| `InvoiceDate` | Date of the document | default | default | default | default | default |  |
| `InvoiceDueDate` | Due date (delivery date on purchase orders) | default |  | default |  |  |  |
| `ExpiryDate` | Quote expiry date |  |  |  | default |  |  |
| `Reference` | Reference (first 10 characters on statements) | default | default | default | default | default |  |
| `QuoteTitle` | Quote title |  |  |  | default |  |  |
| `Summary` | Quote summary |  |  |  | default |  |  |
| `QuoteTerms` | Quote terms |  |  |  | default |  |  |
| `DeliveryDetail` | Delivery date, address, phone and instructions |  |  | default |  |  |  |
| `DeliveryAddress` | Delivery detail part |  |  | default |  |  |  |
| `DeliveryContact` | Delivery detail part |  |  | default |  |  |  |
| `DeliveryPhone` | Delivery detail part |  |  | default |  |  |  |
| `DeliveryInstructions` | Delivery detail part |  |  | default |  |  |  |

Notes:

- `InvoiceTitle`: Xero's field table prints it as INVOICETITLE; every Xero sample template uses InvoiceTitle. Merge names are case-insensitive, so we emit the spelling Xero's own working templates use.

## Organisation and contact

| Field | What it prints | Invoice | Credit note | Purchase order | Quote | Statement | Row |
|---|---|---|---|---|---|---|---|
| `ContactName` | Contact's name | default | default | default | default | default |  |
| `ContactPostalAddress` | Contact's combined postal address | default | default | default | default | default |  |
| `ContactAccountNumber` | Contact's account number | default | default | default | default | default |  |
| `ContactTaxDisplayName` | Contact's tax label (only when the contact has a tax number) | default | default | default | default | default |  |
| `ContactTaxNumber` | Contact's tax number | default | default | default | default | default |  |
| `OrganisationName` | Organisation's legal or trading name | default | default | default | default | default |  |
| `OrganisationPostalAddress` | Organisation's combined postal address | default | default | default | default | default |  |
| `OrganisationTaxDisplayName` | Organisation's tax label (e.g. ABN, GST No., VAT No.) | default | default | default | default | default |  |
| `OrganisationTaxDisplayNumber` | Organisation's tax number | default | default | default | default | default |  |
| `RegisteredOffice` | Organisation address and tax information (UK legal requirement) | default | default | default | default | default |  |
| `RegistrationNumber` | Registration number (AU: ABN) | insert | insert | insert | insert |  |  |
| `ContactContactNumber` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactEmailAddress` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactFirstName` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactLastName` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPhysicalAddress` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPhysicalAddressLines` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPhysicalAttentionTo` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPhysicalCity` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPhysicalCountry` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPhysicalPostCode` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPhysicalRegion` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPostalAddressLines` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPostalAttentionTo` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPostalCity` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPostalCountry` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPostalPostCode` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `ContactPostalRegion` | Contact detail or address part | insert | insert | insert | insert | insert |  |
| `OrganisationPhysicalAddress` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPhysicalAddressLines` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPhysicalAttentionTo` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPhysicalCity` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPhysicalCountry` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPhysicalPostCode` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPhysicalRegion` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPostalAddressLines` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPostalAttentionTo` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPostalCity` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPostalCountry` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPostalPostCode` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationPostalRegion` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |
| `OrganisationTaxNumber` | Organisation address part or tax file number | insert | insert | insert | insert | insert |  |

## Line items

| Field | What it prints | Invoice | Credit note | Purchase order | Quote | Statement | Row |
|---|---|---|---|---|---|---|---|
| `ItemCode` | Inventory item code | default | default | default | default |  | `LineItem` |
| `ItemName` | Inventory item name | insert | insert | insert | insert |  | `LineItem` |
| `Description` | Line description (statement: document title and number) | default | default | default | default | default |  |
| `Quantity` | Line quantity | default | default | default | default |  | `LineItem` |
| `UnitAmount` | Price per unit | default | default | default | default |  | `LineItem` |
| `DiscountPercentage` | Discount percentage for the line | insert |  | insert | insert |  | `LineItem` |
| `DiscountAmount` | Line discount amount | insert |  | insert | insert |  | `LineItem` |
| `DiscountedUnitPrice` | Unit price less discount | insert |  | insert | insert |  | `LineItem` |
| `TaxPercentageOrName` | Tax rate for the line | default | default | default | default |  | `LineItem` |
| `TaxPercentage` | Tax percentage for the line | insert | insert | insert | insert |  | `LineItem` |
| `TaxRateName` | Full tax rate name for the line | insert | insert | insert | insert |  | `LineItem` |
| `TaxOnLineAmount` | Tax amount for the line | insert | insert | insert | insert |  | `LineItem` |
| `LineAmount` | Line amount | default | default | insert | default |  | `LineItem` |
| `TaxInclusiveUnitAmount` | Tax-inclusive unit amount (swap pair with UnitAmount) | insert | insert | insert | insert |  | `LineItem` |
| `TaxInclusiveLineAmount` | Tax-inclusive line amount (swap pair with LineAmount) | insert | insert | insert | insert |  | `LineItem` |
| `TaxInclusiveDiscountAmount` | Tax-inclusive discount amount | insert |  | insert | insert |  | `LineItem` |
| `TaxInclusiveDiscountUnitPrice` | Tax-inclusive discounted unit price | insert |  | insert | insert |  | `LineItem` |

Notes:

- `Description`: Statements use Description inside the Line region instead of LineItem.
- `TaxPercentageOrName`: Xero's insert table spells it TaxPercentageorName; the default table, samples and partner guide use TaxPercentageOrName.
- `LineAmount`: Not in the purchase order default list, but purchase orders show amounts and TaxInclusiveLineAmount is insertable there. Not yet confirmed by an upload to Xero; preview a draft purchase order.

## Totals and tax

| Field | What it prints | Invoice | Credit note | Purchase order | Quote | Statement | Row |
|---|---|---|---|---|---|---|---|
| `InvoiceSubTotal` | Total excluding tax | default | default | default | default |  |  |
| `TaxCode` | Tax component name (in the TaxSubTotal region) | default | default | default | default |  | `TaxSubTotal` |
| `TaxTotal` | Tax component amount (in the TaxSubTotal region) | default | default | default | insert |  | `TaxSubTotal` |
| `InvoiceTotal` | Total including tax | default | default | default |  |  |  |
| `InvoiceTotalNetPayments` | Payments and credits applied | default | insert |  |  |  |  |
| `InvoiceAmountDue` | Total less payments | default |  | default | default |  |  |
| `PaidAmount` | Paid amount (statement: per line) | default |  |  |  | default |  |
| `InvoiceTaxTotal` | Single tax total | insert | insert | insert | insert |  |  |
| `TaxUnitName` | Label for the single tax total | insert | insert | insert | insert |  |  |
| `TotalDiscountAmount` | Total discount | insert |  | insert | insert |  |  |
| `TaxInclusiveTotalDiscountAmount` | Tax-inclusive total discount | insert |  | insert | insert |  |  |
| `QuantityTotal` | Sum of line quantities |  |  | insert | insert |  |  |
| `NetGoodsAmount` | Net goods amount (UK sample template) | insert |  |  |  |  |  |

Notes:

- `TaxTotal`: Not listed for quotes, although the TaxSubTotal region is required there. If it prints blank on a quote, use InvoiceTaxTotal instead. Not yet confirmed by an upload to Xero.

## Currency

| Field | What it prints | Invoice | Credit note | Purchase order | Quote | Statement | Row |
|---|---|---|---|---|---|---|---|
| `InvoiceCurrency` | Document currency code | default | default | default | default |  |  |
| `CurrencyRate` | Currency rate | insert | insert | insert | insert |  |  |
| `DefaultCurrency` | Organisation's base currency | insert | insert | insert | insert |  |  |
| `DefaultCurrencyTaxAmount` | Tax amount in base currency | insert | insert | insert | insert |  |  |
| `MultiCurrencyDisplayMessage` | Multi-currency display message | insert | insert | insert | insert |  |  |
| `DefaultCurrencyTaxMessage` | Tax in base currency message (multi-currency) | default | default | default | default |  |  |
| `CurrencyConversionMessage` | Currency conversion message (multi-currency) | default | default | default | default |  |  |

## Online payment

| Field | What it prints | Invoice | Credit note | Purchase order | Quote | Statement | Row |
|---|---|---|---|---|---|---|---|
| `PaymentMessageAndUrl` | Pay-online message and link | default |  |  |  |  |  |
| `PaymentImage` | Payment service card logos | default |  |  |  |  |  |
| `PayPalMessageAndUrl` | Legacy PayPal message and link | insert |  |  |  |  |  |
| `PayPalImage` | Legacy PayPal image | insert |  |  |  |  |  |

## Statements

| Field | What it prints | Invoice | Credit note | Purchase order | Quote | Statement | Row |
|---|---|---|---|---|---|---|---|
| `LongReference` | Full reference on statements |  |  |  |  | insert | `Line` |
| `StatementDate` | Date the statement was produced |  |  |  |  | default |  |
| `StartDate` | Statement period start |  |  |  |  | default |  |
| `OpeningBalance` | Balance at the start of the period (activity statements) |  |  |  |  | default |  |
| `DueDate` | Due date of the statement line |  |  |  |  | default | `Line` |
| `Amount` | Amount of the statement line |  |  |  |  | default | `Line` |
| `Balance` | Running balance |  |  |  |  | default | `Line` |
| `Currency` | Currency ISO code |  |  |  |  | default |  |
| `CurrencyName` | Currency name |  |  |  |  | default |  |
| `OverdueAmount` | Overdue amount |  |  |  |  | default |  |
| `CurrentDueAmount` | Current amount due |  |  |  |  | default |  |
| `TotalDueAmount` | Balance due |  |  |  |  | default |  |

"Row" names the region row a field has to sit in. Fields without a row go anywhere in the document.

## Sources

- **F15**: Xero help, "Customise invoice branding DOCX template by adding, deleting or moving fields" (help.xero.com/int/Settings_InvoiceBrandingFields, Wayback snapshot 2015-05-10)
- **F17**: The same article, AU edition (help.xero.com/au/Settings_InvoiceBrandingFields, Wayback snapshot 2017-07-22)
- **REQ**: Xero help, "Why can't I upload, send or print a customised invoice template?" (help.xero.com/int/InvoiceBrandingTableFields, 2015)
- **SAMPLE**: Xero's own sample DOCX templates (help.xero.com/Help/howto/DOCX-invoice-template-payment-advice-{AU,NZ,UK,US,INT}.docx, 2015)
- **PARTNER**: Living Business, "Tips for Advanced Invoice Templates" (switch syntax examples)
