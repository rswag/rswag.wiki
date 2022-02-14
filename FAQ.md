# Frequently Asked Questions

## How can I document a response without testing it?

You can use `xit` instead of run_test!
```ruby
response '403', 'forbidden' do
  xit
end
```
Credit goes to @khalilgharbaoui in this comment: https://github.com/khalilgharbaoui

## How can I submit arrays through query parameters?

### For OpenApi 2:
The `collectionFormat` keyowrd argument argument allows you to specify `:multi` to allow multiple values for a query parameter.
```ruby
parameter name: :'checkboxes[]', in: :query, type: :array, collectionFormat: :multi
# /?checkboxes[]=Value 1&checkboxes[]=Value 2
```
Credit goes to @domaindrivendev in this comment: https://github.com/rswag/rswag/issues/99#issuecomment-338451217

For more information see https://swagger.io/docs/specification/2-0/describing-parameters/ -> "Array and Multi-Value Parameters"

### For OpenApi 3
The `style` and `explode` keyword arguments allow you to choose how the array query parameters are serialized.
```ruby
parameter name: 'widget', in: :query, type: :array, style: :form, explode: true, items: { type: string }
# /?widget[]=foo&widget[]=bar
```
For more information & different serialization styles see https://swagger.io/docs/specification/serialization/
