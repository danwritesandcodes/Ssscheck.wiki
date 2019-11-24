In a team with many writers supporting a large documentation set,
enforcing a consistent writing style with close adherence to the
corporate style guide can be challenging. One check that can help
is to scan the document for terms forbidden by the style guide and
provide suggestions for correction.

The SssCheck tool checks document text for errors in word usage that
might violate rules in a style guide. This project implements a check
of six rules from the [Microsoft Style
Guide](https://docs.microsoft.com/en-us/style-guide/welcome/); a proper style guide checker would include many more checks.

## Example text

As an example, consider the following text which contains a style error:

>For black box designs, you apply different connection rules ...

## Example report

The SssCheck tool generates the following report based on the example
text:

```
Error: Document contains the following style errors:
... For black box designs, you apply different ... [Do not use black box, use another term]
```

The report includes the context in which the error appeared and a
message about the style guide violation. In this case, black box is
forbidden term and should not be used.

[Spell Checking>](4-Spell-Checking)

