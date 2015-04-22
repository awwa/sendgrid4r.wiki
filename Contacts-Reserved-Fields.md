# [Reserved Fields](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Reserved-Fields)
## #get_reserved_fields
List fields that are reserved and can't be used for custom field names.
```Ruby
fields = client.get_reserved_fields
fields.each do |field|
  puts field.name # => 'first_name'
  puts field.type # => 'text'/'date'/'number'
end
```
