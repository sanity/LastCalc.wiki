Parsers should be non-destructive unless there is an explicit instruction to change something.

eg. 1+1 should not be replaced by the number 2, but rather should be converted to an Expression object representing the expression "1+1"
