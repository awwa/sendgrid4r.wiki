# [Custom Fields](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Custom-Fields)
## #post_custom_field
Add a Single Custom Field.
```Ruby
field = client.post_custom_field(name: 'birthday', type: 'text')
puts field.id    # => Fixnum
puts field.name  # => 'birthday'
puts field.type  # => 'text'
```
With block call:
```Ruby
client.post_custom_field(name: 'birthday', type: 'text') do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::CustomFields.create_field(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::CustomFields::Field
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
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
With block call:
```Ruby
client.get_custom_fields do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::CustomFields.create_fields(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::CustomFields::Fields
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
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
With block call:
```Ruby
client.get_custom_field(custom_field_id: field.id) do |resp, req, res|
  resp = SendGrid4r::REST::Contacts::CustomFields.create_field(
    JSON.parse(resp)
  )
  puts resp   # => SendGrid4r::REST::Contacts::CustomFields::Field
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #delete_custom_field
Delete a Single Custom Field.
```Ruby
client.delete_custom_field(custom_field_id: field.id)
```
With block call:
```Ruby
client.delete_custom_field(custom_field_id: field.id) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPAccepted
end
```
