Modifiers are used to modify target_cfg! macro and branches behavior.

## 1. target_cfg! modifiers

### 1.1. Location
target_cfg! macro modifiers are added at the beginning of the macro, between brackets `[]`, before branches.
> target_cfg! { [_modifiers_]? }

Multiple modifiers are separated by comma `,`.

### 1.2. List
|    | Name             | Description                                                                                                                                                                                 |  Default |
|----|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|
| @  | Debug            | target_cfg! macro will only be enabled during Debug.                                                                                                                                        | Disabled |
| ?  | Doc              | Enable documentation of elements in branches.                                                                                                                                               |  Enabled |
| #  | Print            | Make target_cfg! panic! with details.                                                                                                                                                       | Disabled |
| $  | Guard            | Guard panic! when `*` branch modifier are compiled at release.                                                                                                                              |  Enabled |
| =1 | Active<br>branch | Count of active branch allowed. By default only 1 branch is allowed and expected.<br>It can be changed using combination of comparison operator `!`, `=`, `>`, `<` to<br>define a new rule. |  Enabled |
| !  | Not              | Disable a modifier. Usually used to disabled a default modifier.                                                                                                                            |     -    |