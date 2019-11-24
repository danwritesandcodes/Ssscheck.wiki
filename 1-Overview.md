The Syntax-Style-Spelling Checker (SssCheck) is a demonstration
project, written in Java, that performs the following checks on
a command reference document:

* Command syntax check against a golden list of commands
* Spelling check
* Style guide check against a custom collection of style rules

SssCheck runs from the command line and reads PDF, HTML, or plain text
documents. The tool performs the syntax, style, and spelling checks,
records any errors, and writes the errors to the terminal. For each
error, the report lists the violation and displays the context in
which the error occurred.

## Example

Consider the following command reference text that contains syntax,
style, and spelling errors highlighted in bold:

>After creating the connection assessment partitions, you can use the
AutoGen **/startGUI** command to start the **graphcal** user interface
to perform connection assessment. Avoid using the **AutoGenx** command
with no options. For **black box** designs, you apply different
connection rules to the paths in the partition and adjust the number
of inductors and memristors on a bus to reduce parametric variation.

The SssCheck tool examines this text and identifies the following potential errors:

```
$ java -jar ssscheck.jar example.txt
Error: Option /startGUI is not an option for the previous command (AutoGen)
Error: No match for likely command AutoGenx
  Did you mean any of the following: AutoGen

Error: Document contains the following style errors:
... assessment. For black box designs, you apply ... [Do not use black box, use another term]

Warning: Potential misspells (6 ignored words):
  graphcal
```

Based on this output, you can edit your document to correct the
reported issues. Error checking is described in detail in the
following sections.

[Command Checking >](2-Command-Checking)
