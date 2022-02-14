# Documenting a query parameter
OAS2:
```ruby
parameter name: :coin, in: :query, type: :string
```
OAS3:
```ruby
parameter name: :coin, in: :query, schema: { type: string }
```

# Documenting a query parameter with a list of allowed values
```ruby
parameter name: :coin, in: :query, type: :string, enum: ['penny', 'nickel', 'dime', 'quarter']
```
# Documenting a custom header parameter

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
```
# Documenting a response that is an array of objects
```ruby
schema type:  :array, items: { '$ref' => '#/definitions/profile_search' }
```
Credit to @heaven for the example https://github.com/rswag/rswag/issues/195#issuecomment-463977357