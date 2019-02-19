# Cron

## Setting

```ruby
Sail.set(:my_cron_setting, "0 * * * *")
```

## Getting

```ruby
Sail.get(:my_cron_setting)
=> true

Sail.get(:my_date_setting) do |setting_value|
  puts setting_value
end
=> true
```

## Examples

Cron settings return true if the current time matches the passed cron expression. This can be used for specific checks in recurring events.

```ruby
class Entry < ApplicationRecord
  .
  .
  .

  def created_at_top_of_the_hour?
    Sail.get(:top_of_the_hour_cron)
  end
end
```