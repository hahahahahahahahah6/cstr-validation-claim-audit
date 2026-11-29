# CSTR identifier claim audit

This offline tool audits documented cstr-identifier claims against Python source calls. It reads root README and Markdown documents beneath docs, ignoring fenced blocks, and parses source without executing it. English-language claims are niche in Chinese science-data contexts.

## Usage

```sh
cstr-validation-claim-audit audit . --json
python3 -m cstr_validation_claim_audit audit . --fail-on medium --ignore vendor/
```

The optional root defaults to the current directory. Repeat `--ignore` for additional path prefixes. The default threshold is high; medium also fails on test-only evidence. Exit status is 0 for a pass, 2 for findings at the chosen threshold, and 1 for usage or I/O errors. Use `--verbose` for counts.

```text
documented-cstr-validation-claim-false
documented-no-cstr-validation-claim-false
```

A positive claim without production evidence is high severity, or medium when evidence occurs only in tests. A negative claim contradicted by production evidence is high severity. Test-only evidence does not contradict a negative claim.

## Matched phrases

```text
validate cstr
validates cstr
validating cstr
cstr validation
cstr validations
cstr validator
cstr validation check
cstr check
check cstr
verify cstr
cstr verification
cstr is valid
cstr is invalid
valid cstr
invalid cstr
cstr validity
cstr format validation
validate cstr format
cstr length validation
cstr character validation
is valid cstr
is cstr valid
cstr validation library
cstr validation function
cstr validation tool
checks cstr
checking cstr
verifies cstr
verifying cstr
validate china science and technology resource
validates china science and technology resource
validating china science and technology resource
china science and technology resource validation
china science and technology resource validations
china science and technology resource validator
china science and technology resource validation check
china science and technology resource check
check china science and technology resource
verify china science and technology resource
china science and technology resource verification
china science and technology resource is valid
china science and technology resource is invalid
valid china science and technology resource
invalid china science and technology resource
china science and technology resource validity
china science and technology resource format validation
validate china science and technology resource format
is valid china science and technology resource
is china science and technology resource valid
china science and technology resource validation library
no cstr validation
does not validate cstr
no cstr validator
no cstr validation check
does not support cstr validation
without cstr validation
cstr validation not supported
cstr validation not available
cannot validate cstr
cannot check cstr
does not check cstr
no cstr check
does not verify cstr
no cstr verification
cstr validation not implemented
does not validate cstr format
no china science and technology resource validation
does not validate china science and technology resource
no china science and technology resource validator
china science and technology resource validation not supported
cannot validate china science and technology resource
does not verify china science and technology resource
no china science and technology resource verification
china science and technology resource validation not implemented
```

```text
cstr
china science and technology resource
cstr.cn
identifier
resource code
registration code
type code
internal identifier
```

## Phrase hazards

```text
validate cstr
```

The bare phrase above can describe a manual runbook step.

```text
cstr validation
```

The bare phrase above can describe a roadmap feature.

```text
cstr validator
```

The bare phrase above can describe a hosted web page.

```text
cstr check
```

The bare phrase above can describe a field-presence lint rule.

```text
check cstr
```

The bare phrase above can describe a manual runbook step.

```text
verify cstr
```

The bare phrase above can describe a visual account confirmation.

```text
cstr validation check
```

The bare phrase above can describe a field-presence check.

```text
valid cstr
```

The bare phrase above can appear as example output.

```text
cstr is valid
```

The bare phrase above can appear as example error text.

```text
cstr is invalid
```

The bare phrase above can name a configuration flag or column.

```text
cstr validity
```

The bare phrase above can describe a format without code.

```text
cstr format validation
```

The bare phrase above can describe a shape-only check.

```text
validate cstr format
```

The bare phrase above can name a specification section.

```text
validate china science and technology resource
```

The bare phrase above can describe a manual runbook step.

```text
china science and technology resource validation
```

The bare phrase above can describe a manual runbook step.

```text
check china science and technology resource
```

The bare phrase above can describe a manual runbook step.

```text
verify china science and technology resource
```

The bare phrase above can name a specification section.

```text
china science and technology resource check
```

The bare phrase above can name a reference-data checklist item.

```text
china science and technology resource validation check
```

The bare phrase above can describe a result from an external platform.

```text
china science and technology resource validator
```

The bare phrase above alone names a string without judging it.

```text
cstr
```

The bare phrase above alone does not claim a judgement.

```text
china science and technology resource
```

The bare phrase above alone does not claim a judgement.

```text
cstr.cn
```

The bare phrase above alone does not claim a judgement.

```text
identifier
```

The bare phrase above alone does not claim a judgement.

```text
resource code
```

The bare phrase above alone does not claim a judgement.

```text
registration code
```

The bare phrase above alone does not claim a judgement.

```text
type code
```

The bare phrase above alone does not claim a judgement.

```text
internal identifier
```

The bare phrase above alone does not claim a judgement.

## Limitations

A conversion call returns an empty string and never judges a string.

A network fetch asks a service for a record and never judges a string.

A direct parse is a shape check, not a library judgement.

A Handle call judges a wider namespace and is not recognised.

A DOI call judges a digital object identifier string and is not recognised.

An arXiv call judges a preprint identifier string and is not recognised.

A PMID call judges a bare integer string and is not recognised.

A VIAF call judges a virtual authority file identifier string and is not recognised.

An ISBN call judges a book number string and is not recognised.

An ISSN call judges a serial number string and is not recognised.

An ARK call judges an archival resource key string and is not recognised.

The validators package does not provide the relevant route.

The stdnum package does not provide the relevant route.

Strings, comments, imports and bare references do not establish a call.

Syntax errors prevent source evidence.

Calls split across modules do not combine into evidence.

A subprocess invocation does not count.

Roadmap, changelog and TODO prose can produce claims without implemented code.

The library does not establish registration of any string.

There is no check digit, so any four-segment string passes the shape check.

The prefix is optional: 31253.11.sciencedb.00101 is accepted.

A prefixed form passes the shape check: cstr:31253.11.sciencedb.00101 is accepted.

An uppercase form passes the shape check: CSTR:31253.11.SCIENCEDB.00101 is accepted.

Any four dot-separated segments pass the shape check: a.b.c.d is accepted.

A three-segment string fails the shape check: 31253.11.sciencedb is rejected.

A five-segment string fails the shape check: 31253.11.sciencedb.00101.00202 is rejected.

An empty segment fails the shape check: 31253..sciencedb.00101 is rejected.

A hyphen passes the shape check: 31253.11.sciencedb.001-01 is accepted.

An underscore passes the shape check: 31253.11.sciencedb.001_01 is accepted.

A double prefix fails the shape check: cstr:CSTR:31253.11.sciencedb.00101 is rejected.

A URN-wrapped form is rejected: urn:cstr:31253.11.sciencedb.00101 is rejected.

A leading space fails the shape check.

A trailing space fails the shape check.

A trailing newline passes the shape check.

A trailing tab fails the shape check.

A non-ASCII character fails the shape check.

A fragment fails the shape check: 31253.11.sciencedb.00101#frag is rejected.

An empty string fails the shape check.

A conversion call never judges: to_url returns an empty string for any CSTR.

A normalizing call never judges: normalize_pid returns the input unchanged for cstr.

A normalizing call never judges: normalize_pid returns garbage unchanged for garbage input.

A detection call on a passing CSTR returns cstr.

A detection call on a bad CSTR returns nothing.

A detection call on a prefixed CSTR returns cstr.

A detection call on garbage returns nothing.

An integer input raises an error instead of judging.

A None input raises an error instead of judging.

A bytes input raises an error instead of judging.

An IRI call accepts a prefixed CSTR and is not recognised.

The predicate returns a match object, not a boolean.

The judgement is never whether a record exists.

The standard is GB/T 32843-2016: four dot-separated parts name a resource.

Claims in English-language text are niche: the identifier is used mostly in Chinese science data.

The expression uses the dollar anchor, which matches before a trailing newline.

## Differentiation

Fetching a CSTR record over the network is not covered (the record-lookup family).

Reading a CSTR out of text or a document is not covered (the extraction family).

Resolving a CSTR into a URL is not covered (the resolution family).

Turning a CSTR into a landing-page address is not covered (the conversion family).

Checking whether a string is a well-formed digital object identifier string is not covered (the doi family).

Checking whether a string is a well-formed handle-system string is not covered (the handle family).

Checking whether a string is a well-formed uniform resource name is not covered (the urn family).

Checking whether a string is a well-formed archival resource key is not covered (the ark family).

Checking whether a string is a well-formed preprint identifier string is not covered (the arxiv family).

Checking whether a string is a well-formed bare decimal integer string is not covered (the pmid family).

Checking whether a string is a well-formed PubMed Central ID string is not covered (the pmcid family).

Checking whether a string is a well-formed researcher identifier string is not covered (the orcid family).

Checking whether a serial number passes the ISSN check digit is not covered (the issn family).

Checking whether a book number passes the ISBN-10 / ISBN-13 check digit is not covered (the isbn family).

Checking whether a URL is well-formed is not covered (the url family).

Checking whether a string is a well-formed ror string is not covered (the ror family).

Checking whether a string is a well-formed virtual authority file identifier string is not covered (the viaf family).

Checking whether a string is a well-formed wikidata identifier string is not covered (the wikidata family).

Checking whether a string is a well-formed integrated authority file identifier string is not covered (the gnd family).

Checking whether a string is a well-formed software-heritage string is not covered (the swh family).

Checking whether a string is a well-formed openalex identifier string is not covered (the openalex family).

Checking whether a string is a well-formed name identifier string is not covered (the isni family).

Checking whether a library identifier string is well-formed is not covered (the isil family).

Checking whether a string is a well-formed text-content string is not covered (the istc family).

Checking whether a string is a well-formed research-resource string is not covered (the rrid family).

Checking whether a barcode number string is well-formed is not covered (the ean family).

Checking whether a barcode number string is well-formed is not covered (the gtin family).

Checking whether a card number is well-formed is not covered (the credit-card family).

Checking whether an email address is well-formed is not covered (the email family).

Checking whether a phone number is well-formed is not covered (the phone family).

Checking whether a universally unique identifier string is well-formed is not covered (the uuid family).

Checking whether a string is a well-formed six-letter classification string is not covered (the cfi family).

Checking whether a creditor-reference string is well-formed is not covered (the creditor-reference family).

Reading a classification string out of a document is not covered (the classification-code-extraction family).

Looking a string up by its classification code is not covered (the classification-code-lookup family).

Assigning a new classification code to a string is not covered (the classification-code-assignment family).

Checking whether a string is a well-formed hal identifier string is not covered (the hal family).

Checking whether input is checked at all is not covered (the generic validation family).

Checking whether a bank account number passes the IBAN check digit is not covered (the IBAN-validation family).

Checking whether a version string is a well-formed semantic version is not covered (the semver-validation family).

Checking whether a hardware address string is well-formed is not covered (the MAC-address-validation family).

Checking whether a business identifier code string is well-formed is not covered (the BIC-validation family).

Checking whether a cron-expression string is well-formed is not covered (the cron-expression-validation family).

Turning a cron-expression string into a human-readable sentence is not covered (the cron-expression-description family).

Checking whether anything runs on a schedule is not covered (the scheduled-execution family).

Checking whether a date string is well-formed is not covered (the date-validation family).

Checking whether a call times out is not covered (the timeout family).

Checking whether a payment is processed is not covered (the payment-processing family).

Reading a card number out of a document is not covered (the credit-card-extraction family).

Checking whether a user is authenticated is not covered (the auth family).

Hashing a password is not covered (the password-hashing family).

Generating a password is not covered (the password-generation family).

Encrypting a PDF is not covered (the PDF-encryption family).

Sending an email is not covered (the email-sending family).

Sending a text message is not covered (the SMS-sending family).

Reading data out of a document is not covered (the document-extraction family).

Scanning a barcode is not covered (the barcode-scanning family).

Checking whether a password is strong is not covered (the password-strength family).

Checking whether a document matches a JSON Schema is not covered (the JSON-Schema-validation family).

Checking whether a domain name is well-formed is not covered (the domain-validation family).

Checking whether an IP address is well-formed is not covered (the IP-validation family).

Parsing JSON is not covered (the JSON-parsing family).

Matching a regular expression is not covered (the regex family).

Parsing a URL is not covered (the URL-parsing family).

Fetching a URL is not covered (the URL-fetching family).

Resolving a domain name is not covered (the DNS family).

Generating a barcode is not covered (the barcode-generation family).

Reading an account number out of a document is not covered (the account-extraction family).

Reading a vehicle identification number out of a document is not covered (the VIN-extraction family).

Decoding a vehicle identification number is not covered (the VIN-decoding family).

Looking up a vehicle identification number's history is not covered (the VIN-history-lookup family).

Checking whether a hex color string is well-formed is not covered (the hex-color-validation family).

Checking whether a chemical registry number string is well-formed is not covered (the CASRN-validation family).

Checking whether a stock-exchange identifier string is well-formed is not covered (the SEDOL-validation family).

Checking whether a securities identifier string is well-formed is not covered (the ISIN-validation family).

Looking up a securities identifier's record is not covered (the ISIN-record-query family).

Reading a securities identifier out of a document is not covered (the ISIN-extraction family).

Checking whether a security identifier string is well-formed is not covered (the CUSIP-validation family — a CUSIP is a 9-character security identifier with a mod-10 check digit, and judging one says nothing about a CSTR).

Checking whether a device identifier string is well-formed is not covered (the IMEI-validation family).

Checking whether a mobile equipment identifier string is well-formed is not covered (the MEID-validation family).

Checking whether a legacy mobile equipment identifier string is well-formed is not covered (the ESN-validation family).

Checking whether a music number string is well-formed is not covered (the ISMN-validation family).

Checking whether an audiovisual number string is well-formed is not covered (the ISAN-validation family).

Checking whether a release identifier string is well-formed is not covered (the GRid-validation family).

Checking whether a serial number string is well-formed is not covered (the generic-serial-number family).

Checking whether a financial instrument identifier string is well-formed is not covered (the FIGI-validation family).

Looking up a financial instrument identifier's record is not covered (the FIGI-record-query family).

Reading a financial instrument identifier out of a document is not covered (the FIGI-extraction family).

Checking whether a recording code string is well-formed is not covered (the ISRC-validation family).

Checking whether an Ethereum address string is well-formed is not covered (the Ethereum-address-validation family).

Checking whether a Binance Smart Chain address string is well-formed is not covered (the Binance-Smart-Chain-address-validation family).

Checking whether a Tron address string is well-formed is not covered (the Tron-address-validation family).

Checking whether a Litecoin address string is well-formed is not covered (the Litecoin-address-validation family).

Checking whether a Dogecoin address string is well-formed is not covered (the Dogecoin-address-validation family).

Checking whether a bitcoin address string is well-formed is not covered (the bitcoin-address-validation family).

Checking whether a transaction hash string is well-formed is not covered (the transaction-hash-validation family).

Checking whether a private key string is well-formed is not covered (the private-key-validation family).

Looking up a balance or transactions on a block explorer is not covered (the block-explorer family).

Generating an address is not covered (the address-generation family).

Reading an address out of a document is not covered (the address-extraction family).

Confirming receipt of a payment is not covered (the payment-receipt family).

Reading a spreadsheet is not covered (the spreadsheet-reading family).

Generating a spreadsheet is not covered (the spreadsheet-generation family).

Reading a Word document is not covered (the Word-reading family).

Generating a Word document is not covered (the Word-generation family).

Reading a presentation is not covered (the presentation-reading family).

Generating a presentation is not covered (the presentation-generation family).

Extracting text from a PDF is not covered (the PDF-extraction family).

Generating a PDF is not covered (the PDF-generation family).

Merging PDFs is not covered (the PDF-merging family).

Splitting a PDF is not covered (the PDF-splitting family).

Rotating a PDF is not covered (the PDF-rotation family).

Filling a PDF form is not covered (the PDF-form-filling family).

Watermarking a PDF is not covered (the PDF-watermarking family).

Redacting a PDF is not covered (the PDF-redaction family).

Compressing a PDF is not covered (the PDF-compression family).

Annotating a PDF is not covered (the PDF-annotation family).

Checking whether a container number string is well-formed is not covered (the container-number-validation family).

Checking whether a ship number string is well-formed is not covered (the IMO-validation family).

Checking whether a subscriber identity string is well-formed is not covered (the IMSI-validation family).

Checking whether a tax identifier string is well-formed is not covered (the VATIN-validation family).

Checking whether a structured creditor reference string is well-formed is not covered (the creditor-reference-validation family).

Checking whether a classification string is well-formed is not covered (the classification-validation family).

Checking whether a six-character classification string is well-formed is not covered (the CFI-validation family).
