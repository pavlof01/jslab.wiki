# Output Annotations

Annotations let you explain engine output from inside your code. You write a comment that names a piece of the output and what to say about it. After a run, JSLab frames the matching output; clicking the frame opens your note.

They are meant for articles and teaching: the explanation lives in the snippet, so it travels with share links, embeds and output snapshots.

## Quick start

There are three ways in:

- **The help button.** Under the playground output, click **annotations ?**. **Insert template** puts a ready directive above your code; **Load example** opens a snippet that explains real V8 bytecode.
- **The editor.** Type `@` at the start of an empty line and pick **@annotation**. Tab moves between the fields.
- **By hand.** Paste this and edit it:

```js
/* @annotation
match: Add a0, FBV[0]
highlight: Add
title: Add with feedback
text: Adds parameter a to the accumulator and records the operand types in feedback slot 0.
*/
function add(a, b) {
  return a + b;
}
add(1, 2);
```

Run it with V8 and `--print-bytecode`, then click the framed **Add** in the output.

## Fields

| Field        | Required | Meaning                                                                                              |
| ------------ | -------- | ---------------------------------------------------------------------------------------------------- |
| `match`      | yes      | Text to find in the output. Matched literally: case, spaces and punctuation count, no regex.         |
| `text`       | yes      | The note shown on click. The only field that can span several lines (see below).                     |
| `highlight`  | no       | The part of `match` to frame. Must occur exactly once inside `match`. Defaults to the whole `match`. |
| `title`      | no       | Heading of the note. Defaults to the highlighted text.                                               |
| `occurrence` | no       | `all` (the default) or a number from 1: frame only that occurrence of `match`.                       |

Values may be wrapped in single or double quotes; the quotes are removed. Each field may appear once.

### Multi-line text

Write `|` as the value and indent the following lines:

```js
/* @annotation
match: Return
text: |
  Returns whatever is in the accumulator.
  Every function ends with one.
*/
```

## Comment forms

All three forms are read the same way:

```js
/* @annotation
match: Return
text: Returns the accumulator.
*/

/**
 * @annotation
 * match: Return
 * text: Returns the accumulator.
 */

// @annotation
// match: Return
// text: Returns the accumulator.
```

A line-comment directive continues while the next line is also a `//` comment. Directive-shaped text inside strings, template literals and regular expressions is ignored.

## Where annotations show up

- The playground output, both stdout and stderr, for every engine.
- Share links (`/playground?s=`) and the interactive embed (`/embed/playground`, `/embed/bytecode?s=`): the code carries the directives.
- Output snapshot links (`/embed/bytecode?b=`): the snapshot stores the code that produced the output.
- The V8 pipeline: bytecode and AST stages, machine code stages, and the deopt view, where a match against an event's trace line is shown under that event.

Annotations always follow the code of the last run, not unsaved edits in the editor.

## Matching rules and limits

- A `match` that finds nothing is not an error. One snippet runs on several engines, and a note about V8 bytecode will not match JSC output.
- When two annotations overlap, the one that starts earlier in the output wins and the other is reported.
- At most 200 annotations are shown per output; a short `match` on a big dump is cut off with a warning. Use a more specific `match` or `occurrence`.
- In diff view, annotations attach to current lines only, never to deleted ones.

## Mistakes JSLab reports

A warning above the output lists problems in the directives, with the line of the comment:

- a missing or empty `match` or `text`;
- `highlight` that is not part of `match`, or occurs in it more than once;
- an `occurrence` that is not `all` or a positive number;
- a multi-line value in a field other than `text`;
- an unknown or repeated field;
- an overlapping annotation, or too many matches.

See also [[Sharing and Embedding]].
