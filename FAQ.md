# Frequently Asked Questions

## The response is missing an important property but the spec is still passing. Why?
The OpenApi specification RSwag is built on considers all properties optional by default.

In order for them to be required, they must be added to a list of required properties
```diff
schema(
  name: :body,
  in: :body,
  type: :object,
  properties: {
    foo: { type: :string },
    bar: { type: :string },
    baz: { type: :string },
  },
+ required: [:foo, :bar]
)
```

## The response has additional properties but the spec is still passing. Why?
By default any extra properties are ignored. To make the spec fail if any additional properties are detected in the schema us the `additionalProperties: false` parameter.

```diff
schema(
  name: :body,
  in: :body,
  type: :object,
  properties: {
    foo: { type: :string },
    bar: { type: :string },
    baz: { type: :string },
  },
+ additionalProperties: false
)
```


## How can I document a response without testing it?

You can use `xit` instead of run_test!
```ruby
response '403', 'forbidden' do
  xit
end
```
Credit goes to @khalilgharbaoui in this comment: https://github.com/khalilgharbaoui

## How can I submit arrays through query parameters?

### For OpenApi 2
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
parameter name: 'widget[]', in: :query, style: :form, explode: true, schema: {
  type: :array,
  items: { type: :string }
}
let('widget[]') { %w[foo bar] }
# ?widget[]=foo&widget[]=bar
```
For more information & different serialization styles see https://swagger.io/docs/specification/serialization/

## How to send parameter outside of the RSwag schema in the RSpec test?
There's currently no built-in way to do this, but the following workaround has been found by @wscourge

Source: https://github.com/rswag/rswag/issues/356#issuecomment-692473556
```ruby

context "with unrecognized sort param" do
  before do |example|
    example.metadata[:example_group][:operation][:parameters] += [{
      name: "sort[direction]",
      in: :query,
      type: :string,
      required: false
    }]
  end

  let(:"sort[direction]") { "asc" }

  run_test! do |respone|
    expect(json_response["errors"]).to contain_exactly(
    # my serialized response error
    )
  end
end
```

## Why isn't RSwag validating my submitted parameters?
Rswag does not validate submitted request parameters by design. In order to test "unhappy paths" like `400: Bad Request` or `422: Unprocessable Entity` responses, RSwag users need to be able to submit invalid requests.

On top of that, RSwag validating request parameters would not be helpful in most cases. The parameters going through RSwag are only in your tests. If RSwag was validating them before sending them, then it would be one piece of test code checking another piece of test code and nothing would reach your application.