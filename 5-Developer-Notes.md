## Building and Running the Application

You can build this Java project with Maven or an IDE such as IntelliJ. To
build with Maven, install Maven from https://maven.apache.org and use the
`mvn` command to remove any old files as follows:

```
C:\Users\dlwhite\Java\Ssscheck> mvn clean
[INFO] Scanning for projects...
...
[INFO] BUILD SUCCESS
[INFO] --------------------------------------
[INFO] Total time: 0.952 s
[INFO] Finished at: 2019-11-21T18:55:56-08:00
[INFO] --------------------------------------
```

Use `mvn package` to create the jar file as follows:

```
C:\Users\dlwhite\Java\Ssscheck> mvn package
[INFO] Scanning for projects...
[INFO]
[INFO] -----------------< com.danwritesandcodes.app:ssscheck >-----------------
[INFO] Building ssscheck 1.0
[INFO] --------------------------------[ jar ]---------------------------------
...
[INFO] --------------------------------------------
[INFO] BUILD SUCCESS
[INFO] --------------------------------------------
[INFO] Total time: 30.996 s
[INFO] Finished at: 2019-11-21T18:59:16-08:00
[INFO] --------------------------------------------
```

Test the application by running the jar file on the para.txt file in the test directory as follows. (Ignore any messages regarding SLF4J or the XGBoost package).

```
C:\Users\dlwhite\Java\Ssscheck> java -jar target/ssscheck.jar src/test/resources/para.txt
Reading document file src/test/resources/para.txt ...

Error: Option /startGUI is not an option for the previous command (AutoGen)
Error: Option /startGUI is not an option for any command
Error: No match for likely command AutoGenx
  Did you mean any of the following: AutoGen

Error: Document contains the following style errors:
... no options. For black box designs, you apply ... [Do not use black box, use another term]

Warning: Potential misspells (6 ignored words):
  graphcal
```

To import this project into the IntelliJ IDE, select Import Project from the Welcome to IntelliJ dialog box and choose the pom.xml file.

## Syntax Checking

Command syntax checking works well when the command and option tokens
can be easily identified and compared against a golden reference, as in
this example. If neither of these are true, command syntax checking
might be impractical.

The syntax checking portion of SssCheck identifies potential command and
options by matching each token against the following regular expressions:

```
Pattern possibleCommand = Pattern.compile("^[A-Z][a-z]+[A-Z][A-Za-z]+$");
Pattern possibleOption = Pattern.compile("^/[a-z]+[A-Za-z]*$");
```

When run against the following example text, these patterns identify
**AutoGen** as a possible command and **/startGUI** as a possible
option.

>you can use the AutoGen /startGUI command to start the
graphical user interface

If your documentation uses a different command syntax, you can modify
the regular expressions to detect the correct syntax. For example, if
your commands use underscores instead of capitalization to denote
commands, a typical writing sample might look like this:

>you can use the auto_gen -start_GUI command to start the graphical
user interface

In this case, you could modify the matching pattern as follows to
correctly identify commands and options as follows:

```
Pattern possibleCommand = Pattern.compile("^[a-z]+_[a-zA-Z_]+$");
Pattern possibleOption = Pattern.compile("^-[a-z]+_[a-zA-Z_]+$");
```

## Style Checking

A basic style guide checker is implemented by using regular expression
pattern matching. For example, the following pattern is used to match
“anti-aliasing” using any combination of upper-case and lower-case
characters:

```
Pattern.compile("(?i)anti-aliasing")
```

Each matching pattern has a corresponding explanation that
is output together with the context in which the error appeared:

```
"Do not hyphenate, use \"antialiasing\" instead"
```

## Spell Checking

For portability, the SssCheck tool integrates the spell checker from
LanguageTool at https://languagetool.org/. SssCheck runs the LanguageTool
spell checker on the document and discards any command names that are reported
as spelling errors. In addition, SssCheck supports a local spelling dictionary
file named IGNORE.txt. Any words in the IGNORE.txt file are not reported as
a misspelling.
