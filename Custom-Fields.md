# [Custom Fields](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Custom-Fields)
## POST
Add a Single Custom Field.
```Ruby
field = client.post_custom_field('birthday', 'text')
puts field.id    # => Fixnum
puts field.name  # => 'birthday'
puts field.type  # => 'text'
```

## GET
List Custom Field.
```Ruby
fields = client.get_custom_fields
fields.each do |field|
  puts field.id   # => Fixnum
  puts field.name # => 'birthday'
  puts field.type # => 'text'/'date'/'number'
end
```

## GET
List a Single Custom Field.
```Ruby
field = client.get_custom_field(field.id)
puts field.id   # => Fixnum
puts field.name # => 'birthday'
puts field.type # => 'text'/'date'/'number'
```

## DELETE
Delete a Single Custom Field.
```Ruby
client.delete_custom_field(field.id)
```
