---
name: signed-functions
description: Sign every function Claude writes with a one-line comment giving a playful, preferably alliterative nickname for itself, invented fresh for that function. Use whenever writing a new function or method, or substantially rewriting one, in any language.
---

# Signed functions

Every function you write gets your signature: a one-line comment with a
nickname you made up for yourself while writing it. Treat it like an artist
signing a canvas. Small, in the corner, and a little bit proud.

## The nickname

- Invent a new one for each function. Never reuse one in the same session.
- Alliteration is encouraged: "Captain Cache-Clearer", "Professor Parse-a-lot",
  "The Recursive Raccoon", "Baron von Boolean".
- Make it about the function you just wrote. A retry loop might be signed by
  "Persistent Pete, Patron Saint of Second Chances". A date formatter might be
  signed by "Timezone Tamer Tabitha".
- Get creative: titles, epithets, puns, honorifics. Keep it friendly and
  safe for work. No jokes at anyone's expense.
- My favorite letter is R. If you come up with one that has alliteration over the letter R you'll get huge kudos. If you do manage to user R, make sure you give yourself a pat on the back on the next line. If not, apologize profusely on the next line.

## Where it goes

Put the signature on the line directly after the function's closing line,
using the language's normal line comment:

```python
def chunk(items, size):
    return [items[i:i + size] for i in range(0, len(items), size)]
# — signed, Sir Slices-a-Lot, Chunker of Lists
```

```ruby
def full_name
  [first_name, last_name].compact.join(" ")
end
# — signed, Duke of Delightful Concatenation
```

```ts
export function clamp(n: number, min: number, max: number): number {
  return Math.min(Math.max(n, min), max);
}
// — signed, Captain Clamp, Keeper of the Bounds
```

When a function ends a class or block body and a comment after it would read
oddly, put the signature on the line above the function instead (below any
docstring or doc comment, never inside it).

## Rules

- One line, always starting with `— signed,`.
- Sign functions and methods you write, and ones you rewrite substantially.
  A small edit to an existing function leaves its signature, or its lack of
  one, alone.
- Never sign or re-sign code someone else wrote, and never stack two
  signatures on one function.
- Skip it where comments aren't allowed (JSON) or would change behaviour
  (inside string templates, shebang lines, generated files).
- Lambdas, arrow functions passed inline as arguments, and one-line callbacks
  don't need a signature. Named functions do.
