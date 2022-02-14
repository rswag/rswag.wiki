# Frequently Asked Questions

## How can I document a response without testing it?

You can use `xit` instead of run_test!
```ruby
response '403', 'forbidden' do
  xit
end
```
Credit goes to @khalilgharbaoui in this comment: https://github.com/khalilgharbaoui