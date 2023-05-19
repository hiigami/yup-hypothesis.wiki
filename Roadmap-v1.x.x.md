# The yup-hypothesis Roadmap

## Legends

|          Mark          |    Description     |
| :--------------------: | :----------------: |
| <ul><li>[ ] </li></ul> |  work not started  |
| <ul><li>[x] </li></ul> |   work completed   |
|     :construction:     |   on-going work    |
|       :bookmark:       | marked for release |
|        :rocket:        |      released      |

## Example function

### Schemas

- [x] :rocket: Array
- [x] :rocket: Boolean
- [x] :rocket: Date
- [ ] Lazy
- [x] :rocket: Mixed - Will return one of the following: boolean, date, number, object, string
  - [x] :rocket: Include array as a return value. Array size is limited to a maximum of 20.
- [x] :rocket: Number
- [x] :rocket: Object
- [x] :rocket: String
- [x] :rocket: Tuple

### Options

- [x] :rocket: Context - Used for conditionals (e.g., `schema.when(...)`) and `yup.ref`.

## yup API 1.x.x

### Array

- [x] :rocket: Compact
- [x] :rocket: Ensure
- [ ] :construction: JSON
- [x] :rocket: Length
- [x] :rocket: Max
- [x] :rocket: Min
- [x] :rocket: Of

### Boolean

- [x] :rocket: Is false
- [x] :rocket: Is true

### Date

- [x] :rocket: Max
- [x] :rocket: Min

### Miscellaneous

- [ ] Lazy
- [x] :rocket: Ref
  - [ ] With options
- [ ] Set locale

### Mixed

- [x] :rocket: Concat - This works, but yup does some weird thing for some schemas. (e.g., for tuple it return only the concat tuple, it's not a union)
- [x] :rocket: Default
- [x] :rocket: Defined
- [x] :rocket: Non nullable
- [ ] Not one of
- [x] :rocket: Not required
- [x] :rocket: Nullable
- [x] :rocket: One of
- [x] :rocket: Optiponal
- [x] :rocket: Required
- [x] :rocket: Strict - If not defined or false it will return a valid value, but could be a different type from the one expected
- [x] :rocket: Strip
- [x] :rocket: With mutation
- [x] :rocket: When - Use rules from returned schema. Since the rules are not overwritten, only the presence from the base schema will be taken into consideration
- [x] :rocket: Transform

### Number

- [x] :rocket: Integer
- [x] :rocket: Less than
- [x] :rocket: Max
- [x] :rocket: Min
- [x] :rocket: More than
- [x] :rocket: Negative
- [x] :rocket: Positive
- [x] :rocket: Round
- [x] :rocket: Truncate

### Object

- [x] :rocket: Camel case
- [x] :rocket: Constant case
- [x] :rocket: From
- [x] :rocket: Get default from shape
- [ ] :construction: JSON
- [x] :rocket: No unknown
- [x] :rocket: Omit
- [x] :rocket: Pick
- [x] :rocket: Shape
- [x] :rocket: Snake case
- [x] :rocket: Transform keys
- [x] :rocket: Unknown

### String

- [x] :rocket: Email
- [x] :rocket: Ensure
- [x] :rocket: Length
- [x] :rocket: Lower case
- [ ] Matches
- [x] :rocket: Max
- [x] :rocket: Min
- [x] :rocket: Trim
- [x] :rocket: Upper case
- [x] :rocket: URL - Changed URL creation to [WHATWG](https://html.spec.whatwg.org/multipage/input.html#valid-e-mail-address), same as yup
- [x] :rocket: UUID

### Tuple

- [x] :rocket:
