
Spelling checkers within documentation tools have been available for
decades. However, spelling errors still slip into technical documents.
This happens because technical terms and jargon might not exist in a
standard dictionary.

The SssCheck tool does a spelling check on the document and reports
all spelling errors in a single list. While it’s better to catch
errors when you’re writing the document, scanning a list of possible
spelling errors helps you to spot problems in a final check before
publication.

For terms that don’t appear in a dictionary but are correct in
context, you can place the terms into a whitelist file (IGNORE.txt).
Any terms in the whitelist file are removed from the error report.
Additionally, command names and options in the GOLDEN.txt file are
removed from the list of misspelled words.

## Example text

As an example, consider the following text which contains spelling
errors:

> you can use the AutoGen /startGUI command to start the
**graphcal** user interface

The SssCheck tool generates the following spelling error report based
on the example text. In this output, “6 ignored words” refers to the
six words read from the IGNORE.txt file.

```
Warning: Potential misspells (6 ignored words):
  graphcal
```
[Developer Notes >](5-Developer-Notes)

