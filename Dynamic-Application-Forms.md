When defining Application Types, you can create a dynamic form using a template:

```
field_id|Human-readable label
next_field|Another human-readable label|Optional help text
```

The form above would show up as:

![Rendered form screenshot](https://raw.githubusercontent.com/DragoonAethis/Coriolis/main/docs/images/DynamicForms.png)

Rules:

- Lines starting with a hash (`#`) are comments. Empty lines are ignored.
- Values must be separated with a pipe character (`|`). At least 2 values must be specified in a line to be parsed as a dynamic field.
- The first block is the internal form field identifier, which may contain only lowercase letters and underscores (`_`).
- The second block is the human-readable label shown in the form. This is also used while saving the form output into the application.
- The third block is optional and contains the help text to be shown under a given form field.
- Fourth block onwards is currently ignored, but may be used in the future.
- All dynamic fields are currently marked as "required".

The form above, once submitted, would save the following content:

```
- Human-readable label: Something from the user
- Another human-readable label: Even more stuff from the user
- Notes: oh no
```