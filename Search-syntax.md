# Normal and wildcard search

## Operators

| Operator  | Keyword | Description
| ------------- | ------------- | ------------------------------------------------------------------------------------------ |
| AND | _space_ | A _space_ character combines two search terms. Only results that match **both** search terms are returned

## Wildcards

TODO

## Escaping

| Sequence  | Description | Example
| ------------- | ------------- | ------------- |
| _Double quotes_ | Everything in between `""` is treated literally (like _spaces_) | `"/home/user/my folder" *.pdf` → `/home/user/my folder` **AND** `*.pdf` 
| _Backslash_ | `\` escapes the following character (like _space_ or `"`) | `/home/user/my\ folder \"quote\".txt` → `/home/user/my folder` **AND** `"quote".txt`

# Regular expression search

TODO