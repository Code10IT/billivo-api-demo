# Changelog

All notable changes to the Billivo API are in this file.

## 1.8.0 (unreleased)

### Added
- `GET /expenses/paymentMethods`: employees can add their own payment methods (for example, their company card). The list now includes them with `scope` (`company` or `employee`), `subUserId`, `ownerEmail` and `ownerName`. Company payment methods have `scope` = `company` and the other three fields null.
- An expense can have the `paymentMethodId` of a payment method of the employee who registered it. `paymentMethodName` resolves it as for company payment methods.

## 1.7.0 (2026-11-25)

### Added
- `GET /expenses/erp?reviewStatus=pending`: the expenses that no one has reviewed yet, for an ERP that reviews and approves expenses in its own system. Without the parameter, or with `confirmed`, it returns the confirmed ones, as before.
- `GET /expenses/erp?certified=true|false`: only the expenses with (or without) certified digitisation.
- `certification` on every expense of `GET /expenses/erp` and `GET /expenses/export?format=json`: `captureSource`, `certified`, `fileHash`, `fileHashAlgorithm`, `signature`, `signatureAlgorithm`, `signingKeyId`, `signedAt` and `softwareVersion`.
- Request limit: 20 requests per second (bursts of up to 40) for the whole API. Above it, the API answers `429 Too Many Requests`.

### Changed
- Documentation: `POST /expenses/erp` only registers confirmed expenses, a different erpId goes to `rejected`, and an expense imported but not registered comes back in the next sync (deduplicate by `expenseId`).

## 1.6.1 (2026-11-03)

### Fixed
- `POST /invoice`: a corrective invoice of an original invoice that is not in Billivo without `correctedInvoiceDate` is now rejected with a 400 error. Before, Billivo sent the date of the corrective invoice to the AEAT as the date of the original invoice.
- `POST /invoice`: a substitution correction of an original invoice that is not in Billivo without `correctedTotalExclTax` or `correctedTotalTax` now returns a 400 error, not a 500 error.

### Changed
- Documentation: `documentType` of expenses lists its values (`invoice`, `ticket`, `credit_note`), and `documentTypeName` lists its names. An expense with a negative total amount is always `credit_note`.

## 1.6.0 (2026-11-03)

### Added
- Corrective invoices of an original invoice that is not in Billivo (for example, issued in another system). New optional header fields with the data of the original invoice: `correctedInvoiceDate`, `correctedTotalExclTax`, `correctedTotalTax` and `correctedEquivalenceSurchargeTax`.
- `correctedInvoiceDate` is required if the original invoice is not in Billivo. `correctedTotalExclTax` and `correctedTotalTax` are also required for a substitution (`correctiveType` = `S`).
- If the original invoice is in Billivo, Billivo uses its data and ignores these fields.

### Fixed
- `POST /invoice` returned a 500 error ("Cannot read properties of undefined") for a corrective invoice of an original invoice that is not in Billivo.

## 1.5.0 (2026-10-26)

### Added
- `paidSource` and `paidBy` fields on expenses: how the expense was marked as paid (`web`, `api` or `payment_method`) and the email of the user who did it. null when the expense is not paid, and for expenses marked as paid before this version.
- `paid` filter on `GET /expenses/export`: `true` returns only paid expenses, `false` only unpaid ones.

## 1.4.3 (2026-10-26)

### Changed
- Documentation only, the API does not change: the `Expense` schema now lists every field that `GET /expenses/export` and `GET /expenses/erp` return. New in the documentation: `documentId`, `companyId`, `createdBy`, `closingDate`, `reviewedBy`, `rejectionReason`, `ocrStatus`, `ocrConfidence`, `ocrConfirmedAt`, `recordHash`, `closingPeriodId`, `createdAt` and `updatedAt`.
- `expenseDate`, `totalAmount` and `categoryId` can be null. `categoryName` and `paymentMethodName` are an empty string when the expense has no category or payment method.
- `PATCH /expenses/status`: the response is the raw expense, not the `Expense` schema (amounts are strings and dates have a time).

## 1.4.2 (2026-10-26)

### Changed
- Documentation only, the API does not change: the `Expense` schema of `GET /expenses/export` and `GET /expenses/erp` now lists `reviewStatus`, `reviewedAt` and `paidAt`, which these endpoints already returned.
- `paidAt` is the date and time when the expense was marked as paid, not the bank payment date.

## 1.4.1 (2026-10-20)

### Changed
- Suppliers: the EU VAT prefix is ignored to compare tax ids, so `ES74894836M` and `74894836M` are the same supplier.

## 1.4.0 (2026-10-20)

### Added
- `GET /expenses/suppliers`: list the suppliers of the expenses.
- `PATCH /expenses/suppliers`: change a supplier, for example to save the ERP id in `erpId`.

## 1.3.2 (2026-10-19)

### Added
- `dueDate`, `iban`, `bic` and `bankName` fields on expenses (payment due date and merchant bank account for a transfer).

## 1.3.1 (2026-10-19)

### Added
- `markAsPaid` field on `GET /expenses/paymentMethods`: an expense that gets this payment method is marked as paid.

## 1.3.0 (2026-10-19)

### Added
- `GET /expenses/paymentMethods`: list the payment methods of the expenses.
- `PATCH /expenses/status`: change the status of an expense.

## 1.2.3 (2026-10-13)

### Changed
- Invoice responses use the new `InvoiceResponseHeader` and `InvoiceResponseItem` schemas.
- `invoiceType` accepts only `F1`, `F2`, `R1` and `R5`.
- `irpf` accepts only `0`, `1`, `7` and `15`.
- The token documentation is clearer.

### Removed
- The `InvoiceResponse` schema.

## 1.2.2 (2026-10-13)

### Added
- `irpfPercent` and `irpfAmount` fields on expenses (IRPF withholding).

## 1.2.1 (2026-10-13)

### Changed
- New invoice statuses: `proforma`, `validating`, `rectified`, `rectifying` and `error`.
- `PATCH /invoice` accepts only the `paid` and `sent` statuses.
- The `PATCH /invoice` response includes `status` and `message`.

## 1.2.0 (2026-09-18)

### Added
- Invoice series: `GET /invoice/series` and `POST /invoice/series`.
- Billivo Expenses endpoints: `GET /expenses/categories`, `GET /expenses/export`, `GET /expenses/erp` and `POST /expenses/erp`.
- Invoice fields: `formatId` on the header, `base64pdf` on the invoice.
- Invoice item fields: `calificacionOperacion`, `operacionExenta`, `equivalenceSurcharge` and `equivalenceSurchargeTax`.
- `ValidationErrorsResponse` schema for validation errors.
- `pagination` and `message` on the invoice list response.

### Changed
- `taxType` accepts only `01`, `02`, `03` and `05`.

## 1.1.0 (2025-08-30 to 2025-12-10)

First public version.

### Added
- `POST /token` to get an access token.
- `GET /invoice`, `POST /invoice` and `PATCH /invoice`.
- Invoice header fields: `invoiceDate`, `correctedInvoiceNumber`, `previousInvoiceNumber`, `correctiveType`, `regimeKey`, `SWIFT`, `bankName` and `paymentTypeDescription`.
