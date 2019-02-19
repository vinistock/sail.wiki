# String

## Setting

```ruby
Sail.set(:my_string_setting, "my specific string")
```

## Getting

```ruby
Sail.get(:my_string_setting)
=> "my specific string"

Sail.get(:my_string_setting) do |setting_value|
  puts setting_value
end
=> "my specific string"
```

## Examples

String settings are the simplest. They are just configurable strings that can be used anywhere in the code.

```ruby
class Comment < ApplicationRecord
  .
  .
  .

  def extract_author
    self.text.scan(Sail.get(:author_string_regex))
  end
end
```