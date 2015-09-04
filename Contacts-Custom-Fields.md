# [Custom Fields](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Custom-Fields)
## #post_custom_field
Add a Single Custom Field.
```Ruby
field = client.post_custom_field(name: 'birthday', type: 'text')
puts field.id    # => Fixnum
puts field.name  # => 'birthday'
puts field.type  # => 'text'
```

## #get_custom_fields
List Custom Field.
```Ruby
fields = client.get_custom_fields
fields.each do |field|
  puts field.id   # => Fixnum
  puts field.name # => 'birthday'
  puts field.type # => 'text'/'date'/'number'
end
```

## #get_custom_field
List a Single Custom Field.
```Ruby
field = client.get_custom_field(custom_field_id: field.id)
puts field.id   # => Fixnum
puts field.name # => 'birthday'
puts field.type # => 'text'/'date'/'number'
```

## #delete_custom_field
Delete a Single Custom Field.
```Ruby
client.delete_custom_field(custom_field_id: field.id)
```
