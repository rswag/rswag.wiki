# Documenting a parameter with a list of allowed values
```ruby
parameter name: :coin, in: :query, type: :string, enum: ['penny', 'nickel', 'dime', 'quarter']
```
# Documenting a header parameter

```ruby
parameter(
  name: 'X-Key-Inflection',
  in: :header,
  schema: {
    type: :string,
    enum: ['snake', 'camel', 'dash', 'pascal'],
  },
  required: false,
  default: 'camel',
)