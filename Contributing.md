# Coding Guidelines

- **Do** lean into TypeScript's types; typing is good. 😄 
- **Do not** silence ESLint warnings unnecessarily; have justifications as to why.
- **Do not** rely on the `!` operator, if possible; assume the typing is correct.
- **Do** use `undefined` when necessary; **do not** use `null`.

# Testing

- **Do** write tests against a live system as much as possible.
- **Do not** use mocks if you can avoid it; they tend to lead to tests that are brittle in the face of refactoring.
- **Do not** use stubs if you can help it; better to test real code than fake code.
- **Do** test for the outcome of running code; if your tests would break if you refactored the underlying code then your test is too coupled to the implementation.

# More …

See https://github.com/microsoft/vscode-python/blob/main/CONTRIBUTING.md and https://github.com/microsoft/vscode-python/blob/main/CODING_STANDARDS.md.