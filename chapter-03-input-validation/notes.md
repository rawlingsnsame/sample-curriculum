# Input Validation and Error Handling

User input cannot be trusted. A form field may be empty, malformed, or deliberately
crafted to break the program. Validation checks that input meets the rules the
program expects before it is used, and it rejects input that does not.

Common checks include confirming that a required field is present, that an email
address has a sensible shape, that a number falls within a range, and that text is
within a length limit. When a check fails, the program should return a clear message
that tells the user what to fix rather than failing silently or crashing.

Error handling deals with the failures that validation cannot prevent, such as a
missing file or a network call that does not respond. Wrapping risky work in a
try and catch block lets the program recover or report the problem instead of
stopping. The aim is a program that fails safely and explains itself.

Validating input at the point it enters the system, close to the form or the request
handler, keeps the rest of the code working with data it can rely on.
