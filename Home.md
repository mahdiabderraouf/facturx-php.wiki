## About
A PHP library for managing Factur-x/ZUGFeRD compliant PDF invoices.

## Features
- **XML generation:** Generate Factur-X XML file from an `Invoice` object, supports the `minimum`, `basicwl` and `basic` profiles (`en16931` and `extended` are on the roadmap).
- **PDF generation:** Generate PDF-A3b Factur-X invoice from a given PDF file and a generated/provided XML file.
- **XML validation:** Validates Factur-X XML against the official XML Schema Definition (XSD) of all five profiles: `minimum`, `basicwl`, `basic`, `en16931` and `extended`.
- **Parsing:** Extract XML file from a Factur-X.

Please note that the profile `XRECHNUNG` is not supported by this library.

The library ships a PHPUnit suite that validates every generated profile against its XSD and round-trips PDFs through poppler. See [8. Contributing](../wiki/8.-Contributing).

---

## Factur-X documentation
This library support the version 1.0 of Factur-X, please refer to the official Factur-X documentation [https://fnfe-mpe.org/factur-x/](https://fnfe-mpe.org/factur-x/).