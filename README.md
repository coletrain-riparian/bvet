# bvet

A touch report for agent-written Blood code.

Blood forces every function to declare the services it uses in a
`needs { ... }` clause. That data exists so someone can check it -
bvet is the checker. Point it at one or more `.blood` files and it
prints the receipt a human approver needs before agent-written code
ships:

- the total footprint: every service the code may touch
- who touches what: each function and its declared effects
- the pure list: functions that declare no effects at all

bvet reads declarations only. It never runs the code it audits.

## Usage

    blood run -- FILE.blood [FILE.blood ...]

## What counts as touching

- A `needs { ... }` clause in a function signature.
- A `provide { ... }` block, which grants services without any
  `needs` clause. Reports mark these `(via provide)` - they are the
  easiest place for agent-written code to quietly gain powers its
  signature never declared, so bvet calls them out separately.

## v1 limits

- A `needs { ... }` clause is read from the line it starts on.
- Only lines that begin a declaration are read as declarations, so
  `fn` and `needs` mentioned in strings or ordinary code are ignored.
- Glosses are provided only for services bvet knows; anything else
  prints as its raw service name. bvet never guesses.

Built with Blood 0.0.28. MIT licensed.
