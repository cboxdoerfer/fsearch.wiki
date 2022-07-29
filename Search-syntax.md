# Normal and wildcard search (FSearch 0.2 and later)

## Operators

| Operator                   | Keyword              | Description
| -------------------------- | -------------------- | ------------------------------------------------------------------------------------ |
| AND                        | _space_, `AND`, `&&` | An AND operator combines two search terms. Only results that match **both** search terms are returned.
| OR                         | `OR`, `\|\|`         | An OR operator combines two search terms. Results that match one or both search terms are returned.
| NOT                        | `NOT`, `!`           | A NOT operator negates the following search term.
| Grouping                   | `(`, `)`             | Search terms can be surrounded by parentheses to group them together.

## Wildcards

| Keyword | Description                      | Example
| ------- | ---------------------------------|--------------------------------------------------- |
| `*`     | Matches zero or more characters  | `*.pdf` matches `document.pdf` but also `.pdf`
| `?`     | Matches exactly one character    | `k?ng` matches `king`, `kong`, `kung`, `k1ng`, etc.

## Modifiers

Modifiers can be applied to a search term. They can also be chained: `folder:case:exact:(backup OR archive)`

| Keyword                     | Description                      | Example
| --------------------------- | -------------------------------- | --------------------------------------------------- |
| `case:` <br /> `nocase:`    | Match case <br /> ignore case    | `case:Test` matches `TestDocument.odt` but not `testdocument.odt` <br /> `nocase:test` matches `TestDocument.odt` and `testdocument.odt`
| `exact:`    | Exact match                      | `exact:test` matches `Test` and `test` but not `testdocument.odt`
| `file:`     | Match files only                 | `file:test` matches a file named `test.odt` but won't find the folder `testfolder`
| `folder:`   | Match folders only               | `file:test` matches a folder named `testfolder` but won't find the file `test.odt`
| `path:` <br /> `nopath:`    | Match the full path <br />  Match only the file/folder name | `path:home` matches a folder named `home` and all its children
| `regex:` <br /> `noregex:`    | Enable regular expression <br /> Disable regular expression <br /> <br />**Note:** All reserved characters used by the FSearch search syntax (e.g. `(`, `)`, `\`)  need to be escaped properly when they're used in the regular expression. This can be achieved by surrounding the whole expression with double quotes `"`. | `file:regex:".+\.pdf$"` matches all files which have the `pdf` extension <br /> 

## Escaping

| Sequence  | Description | Example
| ------------- | ------------- | ------------- |
| _Double quotes_ | Everything in between `""` is treated literally (like _spaces_) | `"/home/user/my folder" *.pdf` → `/home/user/my folder` **AND** `*.pdf` 
| _Backslash_ | `\` escapes the following character (like _space_ or `"`) | `/home/user/my\ folder \"quote\".txt` → `/home/user/my folder` **AND** `"quote".txt`

# Regular expression search

TODO