

### Quotes
Single quotes should be used everywhere unless writing JSON or the string contains them. This makes it easier to create strings containing HTML.

### Naming
Boolean variables or methods returning boolean functions should prefix the variable name with “is” or "has":

`function isAdmin() {}`

`var canEdit = isUser() && isAdmin();`