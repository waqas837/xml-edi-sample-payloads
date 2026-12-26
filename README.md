# xml-edi-sample-payloads

Small test files for developers who validate XML against an XSD, read X12 EDI 810 invoices, or inspect Factur-X Cross Industry Invoice XML.

Each payload is short enough to copy and paste. Two files are intentionally broken so you can compare a passing result with a known failure. The others are valid for the check named in the table.

## Sample files

| File | What it tests | Result |
| --- | --- | --- |
| `xsd/invoice.xsd` | Schema for a small invoice. Target namespace `https://example.com/invoice`, `elementFormDefault="qualified"`. | Schema compiles. |
| `xsd/valid-invoice.xml` | Valid invoice in that namespace. | Valid against `xsd/invoice.xsd`. |
| `xsd/invalid-missing-namespace.xml` | Same invoice, but the default namespace declaration is omitted. | Invalid. libxml2, line 2: `Element 'invoice': No matching global declaration available for the validation root.` |
| `edi-810/valid-810-invoice.edi` | X12 810 with ISA, GS, ST, BIG, two N1 parties, two IT1 lines, TDS, CTT, SE, GE, and IEA. | Structurally valid. ISA is 106 characters. SE01 is 9. TDS `22500` is 225.00 and matches 10 × 12.50 + 4 × 25.00. |
| `edi-810/invalid-810-missing-segment.edi` | Same invoice with the required `TDS` total segment removed. SE01 is updated to 8, so the segment count itself still matches. | Invalid because `TDS` is missing. The SmartMonkey EDI 810 Validator reports `Segment 10 (SE): Missing required TDS total segment.` |
| `peppol-facturx/valid-facturx-minimal.xml` | Factur-X MINIMUM profile Cross Industry Invoice. Guideline ID `urn:factur-x.eu:1p0:minimum`. | Well-formed. Valid against the Factur-X 1.09 MINIMUM XSD, and the MINIMUM Schematron reports no failed assertions. The MINIMUM profile has no invoice lines. |

The namespace error above is the libxml2 wording. The SmartMonkey XML Schema Validator reports the same failure as `XML line 2, column 2: Schemas validity error : Element 'invoice': No matching global declaration available for the validation root.`

## Notes on the EDI files

The element separator is the character immediately after `ISA`, here `*`. The segment terminator is the last character of the ISA segment, here `~`. ISA is fixed length: 106 characters including the terminator.

`SE01` counts segments from `ST` through `SE`. `SE02` matches `ST02`, `GE02` matches `GS06`, and `IEA02` matches `ISA13`. `TDS01` uses two implied decimal places, so `22500` means 225.00.

A local structural check of the valid file found no issues. The same check of the broken file reported only `Missing required TDS segment.` That local check reads the ISA delimiters, confirms the ISA length, looks for ISA, GS, ST, BIG, N1, IT1, TDS, SE, GE, and IEA, and compares the trailer counts, control numbers, CTT line count, and TDS total with the IT1 lines.

## Notes on the Factur-X file

This is the XML that a Factur-X PDF/A-3 file embeds, usually as `factur-x.xml`. It is not a PDF. The MINIMUM profile carries header data only: guideline ID, invoice number, type code, issue date, seller and buyer, currency, and the monetary summation. It does not carry `IncludedSupplyChainTradeLineItem`.

The SmartMonkey Peppol Factur-X Validator looks for invoice line items on Cross Industry Invoice XML. On this file it reports `XML line 2, column 5: No invoice line items were found.` That result is expected for a MINIMUM profile invoice and does not mean the file fails the MINIMUM XSD or Schematron.

## Test Online (Client-Side, No Login)

To test these files online without installing anything, paste them into these browser tools. They run client-side, with no login:

- [XML Schema Validator](https://smartmonkeywebworks.com/tools/xml-schema-validator/) for `xsd/valid-invoice.xml` and `xsd/invalid-missing-namespace.xml`, with `xsd/invoice.xsd` in the schema pane.
- [EDI 810 Validator](https://smartmonkeywebworks.com/tools/edi-810-validator/) for the two X12 810 files.
- [Peppol Factur-X Validator](https://smartmonkeywebworks.com/tools/peppol-facturx-validator/) for the Factur-X XML. See the note above about MINIMUM profile line items.
- [XSD validation errors guide](https://smartmonkeywebworks.com/guides/xsd-validation-errors-guide/) for namespace mismatches and other schema errors.

## Validate locally

```bash
xmllint --noout --schema xsd/invoice.xsd xsd/valid-invoice.xml
xmllint --noout --schema xsd/invoice.xsd xsd/invalid-missing-namespace.xml
```

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 xml-edi-sample-payloads contributors.
