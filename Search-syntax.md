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

## Escaping

| Sequence  | Description | Example
| ------------- | ------------- | ------------- |
| _Double quotes_ | Everything in between `""` is treated literally (like _spaces_) | `"/home/user/my folder" *.pdf` → `/home/user/my folder` **AND** `*.pdf` 
| _Backslash_ | `\` escapes the following character (like _space_ or `"`) | `/home/user/my\ folder \"quote\".txt` → `/home/user/my folder` **AND** `"quote".txt`

# Regular expression search

TODO