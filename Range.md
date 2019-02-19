# Range

## Setting

```ruby
Sail.set(:my_range_setting, 65)
Sail.set(:my_range_setting, "65")
```

## Getting

```ruby
Sail.get(:my_range_setting)
=> 65

Sail.get(:my_range_setting) do |setting_value|
  puts setting_value
end
=> 65
```

## Examples

Range settings are very similar to integer settings, but with a limited range of values. Possible values are (0..99).

```ruby
# app/views/users/_profile.html.erb

<div>
  .
  .
  .
  <img src="<%= user.profile_image_url %>" stlye="border-radius: <%= Sail.get(:profile_img_roundness) %>%;">
</div>
```