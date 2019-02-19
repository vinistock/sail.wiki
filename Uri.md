# Uri

## Setting

```ruby
Sail.set(:my_uri_setting, "https://github.com")
Sail.set(:my_uri_setting, URI("https://github.com"))
```

## Getting

```ruby
Sail.get(:my_uri_setting)
=> #<URI::HTTPS https://github.com> 

Sail.get(:my_uri_setting) do |setting_value|
  puts setting_value
end
=> #<URI::HTTPS https://github.com> 
```

## Examples

Uri settings return a URI object for the given string.

```ruby
class Profile < ApplicationRecord
  .
  .
  .

  def image_url
    Sail.get(:images_base_url)
  end
end
```