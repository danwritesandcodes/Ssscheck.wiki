Command reference documentation can contain hard-to-find typos in
command names and options. Errors are especially common for
documentation that describes a large collection of commands that is
rapidly changing. At best, typos are an annoying distraction for
users. At worst, typos can lead to user frustration, wasted time, and
mistrust in the documentation.

Depending on the command and option syntax, it may be straightforward
to identify and extract words that are likely commands. In this
project, the SssCheck tool extracts likely commands and options that
match a specific pattern. The extracted commands and options are
checked against a golden master command list; if the extracted text
does not appear in the golden list, it is reported as an error.

## Example text

As an example, consider the following text which contains a misspelled
command and an incorrect option:

>After creating the connection assessment partitions, you can use the
AutoGen **/startGUI** command to start the graphcal user interface
to perform connection assessment. Avoid using the **AutoGenx** command
with no options.

## Example report

The SssCheck tool generates the following report based on the example
text:

```
Error: Option /startGUI is not an option for previous command (AutoGen)
Error: No match for likely command AutoGenx
  Did you mean any of the following: AutoGen
```

The following sections describe how SssCheck performs command and
option checking on this example.

## Command Checking
When SssCheck processes document text, it parses each word and
determines whether the word is a likely command, option, or something
else. As implemented, likely commands begin with an upper-case
character followed by lower-case letters and contain one other
upper-case character. Words such as `AutoGen`,
`BuildConnectionAssessment`, and `ReadConnectionRules` are treated as
likely commands; words such as `Autogen` and
`buildconnectionassessment` do not match the pattern and are not
treated as likely commands.

As it reads the example text, SssCheck identifies `AutoGenx` as a
likely command and tries to match it against a command in the golden
list. Since `AutoGenx` is not in the golden list, SssCheck issues an
error message with a suggested correction:

```
Error: No match for likely command AutoGenx
  Did you mean any of the following: AutoGen
```

If the likely command does not closely match any command in the golden
list, no suggestions are generated. In a long, complex document, a
writer can quickly resolve many command typos with this feature. This
feature is also useful for finding obsolete or removed commands
which no longer appear in the golden list.

## Option Checking

SssCheck also identifies likely options in the document text and
compares the options against the options in the golden command list.
In this project, likely options begin with a forward slash (/) followed
by one or more lower-case characters, followed by an upper-case
character. Words such as `/batchFile` and `/useParam` are treated as
likely options; words such as `/Batchfile`, `/batchfile`, and
`batchFile` are not.

As it reads the example text, SssCheck identifies `/startGUI` as a
likely option and matches `/startGUI` against the list of valid
options for the last command read (`AutoGen`). In this example,
`/startGUI` is not a valid option for `AutoGen` and SssCheck
issues an error message.

```
Error: Option /startGUI is not an option for previous command (AutoGen)
```

## Golden Command List

The following golden command list, GOLDEN.txt, is provided for this
example. When this file is placed in the same directory as the source
document, the SssCheck tool reads the GOLDEN.txt file and extracts the
commands and options for comparison against the example text.

```
# This is the golden command file
AutoGen /connectionAssessmentGui /batchFile
BuildConnectionAssessment /connectionPoints /fromBlock /toBlock /genPaths /useRule /removeAll
GetConnectionRules /setRegion
ModifyConnectionAssessment /changeRule
ReadConnectionRules  /useParam
RemoveConnectionRules /setRegion
ReportConnectionRules
SetConnectionRule  /horizontalValue /verticalValue /useValue /unsetValue /useParam /setRegionName /scriptName
WriteConnectionRules /setRegion /useFormat /useParam
```

[Style Checking >](3-Style-Checking)
