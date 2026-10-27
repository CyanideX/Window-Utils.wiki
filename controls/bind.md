# Bind

`controls.bind(data, defaults?, onSave?, opts?)` and `controls.unbind(ctx)` are the only bind functions on `controls`. Every bound control is a method on the context `bind` returns (`c:Checkbox(...)`), not a `controls.*` function.

The full reference is on [bind-system](bind-system).
