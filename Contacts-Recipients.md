# [Recipients](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Recipients)
## #post_recipient
Add a Single Recipient.
```Ruby
params = {}
params['email'] = 'jones@example.com'
params['last_name'] = 'Jones'
params['pet'] = 'Fluffy'
recipient = client.post_recipient(params: params)
puts recipient.created_at     # => Fixnum
recipient.custom_fields.each do |field|
  puts field.id     # => Fixnum
  puts field.name   # => 'birthday'
  puts field.type   # => 'text'/'date'/'number'
end
puts recipient.email          # => 'jones@example.com'
puts recipient.first_name     # => 'Jones'
puts recipient.id             # => 'jones@example.com'
puts recipient.last_clicked   # => nil
puts recipient.last_emailed   # => nil
puts recipient.last_name      # => 'Jones'
puts recipient.last_opened    # => nil
puts recipient.updated_at     # => Fixnum
```
With block call:
```Ruby
params = {}
params['email'] = 'jones@example.com'
params['last_name'] = 'Jones'
params['pet'] = 'Fluffy'
client.post_recipient(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Recipients.create_recipient(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Recipients::Recipient
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #get_recipients
List Recipients.
```Ruby
recipients = client.get_recipients(limit: 100, offset: 0)
recipients.recipients.each do |recipient|
  puts recipient.created_at     # => Fixnum
  recipient.custom_fields.each do |field|
    puts field.id     # => Fixnum
    puts field.name   # => 'birthday'
    puts field.type   # => 'text'/'date'/'number'
  end
  puts recipient.email          # => 'jones@example.com'
  puts recipient.first_name     # => 'Jones'
  puts recipient.id             # => 'jones@example.com'
  puts recipient.last_clicked   # => nil
  puts recipient.last_emailed   # => nil
  puts recipient.last_name      # => 'Jones'
  puts recipient.last_opened    # => nil
  puts recipient.updated_at     # => Fixnum
end
```
With block call:
```Ruby
client.get_recipients do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Recipients.create_recipients(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Recipients::Recipients
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_recipients_count
Get a count of recipients.
```Ruby
puts client.get_recipients_count  # => Fixnum
```
With block call:
```Ruby
client.get_recipients_count do |resp, req, res|
  puts JSON.parse(resp)['recipient_count']  # => Fixnum
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #search_recipients
Read recipients matching search criteria.
```Ruby
params = {}
params['email'] = 'jones@example.com'
recipients = client.search_recipients(params: params)
recipients.recipients.each do |recipient|
  puts recipient.created_at     # => Fixnum
  recipient.custom_fields.each do |field|
    puts field.id     # => Fixnum
    puts field.name   # => 'birthday'
    puts field.type   # => 'text'/'date'/'number'
  end
  puts recipient.email          # => 'jones@example.com'
  puts recipient.first_name     # => 'Jones'
  puts recipient.id             # => 'jones@example.com'
  puts recipient.last_clicked   # => nil
  puts recipient.last_emailed   # => nil
  puts recipient.last_name      # => 'Jones'
  puts recipient.last_opened    # => nil
  puts recipient.updated_at     # => Fixnum
end
```
With block call:
```Ruby
params = {}
params['email'] = 'jones@example.com'
client.search_recipients(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Recipients.create_recipients(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Recipients::Recipients
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_recipient
List a Single Recipient.
```Ruby
recipient = client.get_recipient(recipient_id: 'jones@example.com')
puts recipient.created_at     # => Fixnum
recipient.custom_fields.each do |field|
  puts field.id     # => Fixnum
  puts field.name   # => 'birthday'
  puts field.type   # => 'text'/'date'/'number'
end
puts recipient.email          # => 'jones@example.com'
puts recipient.first_name     # => 'Jones'
puts recipient.id             # => 'jones@example.com'
puts recipient.last_clicked   # => nil
puts recipient.last_emailed   # => nil
puts recipient.last_name      # => 'Jones'
puts recipient.last_opened    # => nil
puts recipient.updated_at     # => Fixnum
```
With block call:
```Ruby
client.get_recipient(recipient_id: 'jones@example.com') do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Recipients.create_recipient(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Recipients::Recipient
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_lists_recipient_belong
List the recipient lists to which the recipient belongs.
```Ruby
lists = client.get_lists_recipient_belong(recipient_id: 'jones@example.com')
lists.lists.each do |list|
  puts list.id              # => Fixnum
  puts list.name            # => 'listname'
  puts list.recipient_count # => Fixnum
end
```
With block call:
```Ruby
client.get_lists_recipient_belong(
  recipient_id: 'jones@example.com'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Lists.create_lists(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Lists::Lists
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #post_recipients
Add Multiple Recipients.
```Ruby
recipient1 = {}
recipient1['email'] = 'jones@example.com'
recipient1['last_name'] = 'Jones'
recipient1['pet'] = 'Fluffy'
recipient2 = {}
recipient2['email'] = 'miller@example.com'
recipient2['last_name'] = 'Miller'
recipient2['pet'] = 'FrouFrou'
params = [recipient1, recipient2]
result = client.post_recipients(recipients: params)
puts result.error_count   # => Fixnum
result.error_indices.each do |index|
  puts index              # => Fixnum
end
puts result.new_count     # => Fixnum
puts result.updated_count # => Fixnum
```
With block call:
```Ruby
recipient1 = {}
recipient1['email'] = @email1
recipient1['last_name'] = @last_name1
recipient1[@custom_field_name] = @pet1
recipient2 = {}
recipient2['email'] = @email2
recipient2['last_name'] = @last_name2
recipient2[@custom_field_name] = @pet2
params = [recipient1, recipient2]
client.post_recipients(recipients: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Recipients.create_result(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Recipients::ResultAddMultiple
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #get_recipients_by_id
Get Multiple Recipients.
```Ruby
recipient_ids = ['jones@example.com', 'miller@example.com']
recipients = client.get_recipients_by_id(recipient_ids: recipient_ids)
recipients.recipients.each do |recipient|
  puts recipient.created_at     # => Fixnum
  recipient.custom_fields.each do |field|
    puts field.id     # => Fixnum
    puts field.name   # => 'birthday'
    puts field.type   # => 'text'/'date'/'number'
  end
  puts recipient.email          # => 'jones@example.com'
  puts recipient.first_name     # => 'Jones'
  puts recipient.id             # => 'jones@example.com'
  puts recipient.last_clicked   # => nil
  puts recipient.last_emailed   # => nil
  puts recipient.last_name      # => 'Jones'
  puts recipient.last_opened    # => nil
  puts recipient.updated_at     # => Fixnum
end
```
With block call:
```Ruby
recipient_ids = ['jones@example.com', 'miller@example.com']
@client.get_recipients_by_id(recipient_ids: recipient_ids) do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Recipients.create_recipients(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Recipients::Recipients
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #delete_recipient
Delete a Recipient.
```Ruby
client.delete_recipient(recipient_id: 'jones@example.com')
```
With block call:
```Ruby
client.delete_recipient(recipient_id: 'jones@example.com') do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```

## #delete_recipients
Delete Multiple Recipients.
```Ruby
recipient_ids = ['jones@example.com', 'miller@example.com']
client.delete_recipients(emails: recipient_ids)
```
With block call:
```Ruby
recipient_ids = ['jones@example.com', 'miller@example.com']
@client.delete_recipients(emails: recipient_ids) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```
