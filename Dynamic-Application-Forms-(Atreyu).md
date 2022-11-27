**Note:** These are old-style dynamic forms which are no longer in use after Atreyu.

When defining Application Types, you can create a dynamic form using a template:

```
field_id|text|Human-readable label
next_field|text|Another human-readable label|help:Optional help text
```

Form fields for contact details and optional notes are always added. The form field set above would show up as:

![Rendered form screenshot](https://raw.githubusercontent.com/DragoonAethis/Coriolis/main/docs/images/DynamicForms.png)


## Rules

- Lines starting with a hash (`#`) are comments. Empty lines are ignored.
- Values must be separated with a pipe character (`|`).
- At least 3 values must be specified in a line to be parsed as a dynamic field.
- The first value is the internal form field identifier, which may contain only lowercase letters and underscores (`_`) and must be unique within a given form. `name`, `email`, `phone` and `notes` are not valid identifiers and will be ignored.
- The second value is the field type - see below for a list of supported types.
- The third block is the human-readable label shown in the form. This is also used while saving the form output into the application.
- Fourth block onwards are "extras" - some field types use them for extra functionality.


## Types and Extras

### `text`

Adds a plain text field to the form. Does not support any additional extras.

### `email`

Same as `text`, but validates that the field contains a valid e-mail address.

### `phone`

Same as `text`, but validates that the field contains a valid phone number.

### `checkbox`

Renders a checkbox. Useful for age gating and mandatory acknowledgements.

### `choices`

Adds a selection box. Requires an extra, `choices`, where available semicolon-separated choices are listed.

Example: `flavor|choices|Favorite ice cream flavor?|choices:Vanilla;Banana;Chocolate`

### All types

For all types, the following extras are supported:

- `help:Help label content` - adds a help text under the form field.
- `required:0` - determines whenever a field is required. Must be `0` or `1`.


## Saved Output

The form above, once submitted, would save the following content:

```
- Human-readable label: Something from the user
- Another human-readable label: Even more stuff from the user
- Notes: oh no
```