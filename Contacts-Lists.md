# [Lists](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Lists)
## #post_list
Add a Single List.
```Ruby
list = client.post_list(name: 'new_list')
puts list.id              # => Fixnum
puts list.name            # => 'new_list'
puts list.recipient_count # => Fixnum
```
With block call:
```Ruby
client.post_list(name: 'new_list') do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Lists.create_list(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Lists::List
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #get_lists
Read all Lists.
```Ruby
lists = client.get_lists
lists.each do |list|
  puts list.id              # => Fixnum
  puts list.name            # => 'new_list'
  puts list.recipient_count # => Fixnum
```
With block call:
```Ruby
client.get_lists do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Lists.create_lists(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Lists::Lists
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_list
Get a Single List.
```Ruby
list = client.get_list(list_id: list.id)
puts list.id              # => Fixnum
puts list.name            # => 'new_list'
puts list.recipient_count # => Fixnum
```
With block call:
```Ruby
client.get_list(list_id: list.id) do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Lists.create_list(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Lists::List
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #patch_list
Update a Single List.
```Ruby
edit_list = client.patch_list(list_id: list.id, name: 'edit_list')
puts edit_list.id   # => Fixnum
puts edit_list.name # => 'edit_list'
```
With block call:
```Ruby
client.patch_list(list_id: list.id, name: 'edit_list') do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Lists.create_list(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Lists::List
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_recipients_from_list
List Recipients from a Single List.
```Ruby
limit = 100
offset = 0
recipients = client.get_recipients_from_list(
  list_id: list.id, limit: limit, offset: offset
)
recipients.recipients.each do |recipient|
  puts recipient.created_at   # => Time
  puts recipient.email        # => 'e@example.com'
  puts recipient.first_name   # => 'Ed'
  puts recipient.id           # => 'e@example.com'
  puts recipient.last_clicked # => nil
  puts recipient.emailed      # => nil
  puts recipient.name         # => nil
  puts recipient.opened       # => nil
  puts recipient.updated_at   # => Time
end
```
With block call:
```Ruby
limit = 100
offset = 0
client.get_recipients_from_list(
  list_id: list.id, limit: limit, offset: offset
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Recipients.create_recipients(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Contacts::Recipients::Recipients
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #delete_recipient_from_list
Delete a Single Recipient from a Single List.
```Ruby
client.delete_recipient_from_list(
  list_id: list.id, recipient_id: 'e@example.com'
)
```
With block call:
```Ruby
client.delete_recipient_from_list(
  list_id: list.id, recipient_id: 'e@example.com'
) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```

## #delete_list
Delete a Single List.
```Ruby
client.delete_list(list_id: list.id)
```
With block call:
```Ruby
client.delete_list(list_id: list.id) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```

## #delete_lists
Delete Multiple lists.
```Ruby
list_ids = [list1.id, list2.id]
client.delete_lists(list_ids: list_ids)
```
With block call:
```Ruby
client.delete_lists(list_ids: [list1.id, list2.id]) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```

## #post_recipients_to_list
Add Multiple Recipients to a Single List.
```Ruby
recipients = [@email1, @email2]
client.post_recipients_to_list(list_id: list.id, recipients: recipients)
```
With block call:
```Ruby
client.post_recipients_to_list(
  list_id: list.id, recipients: recipients
) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPCreated
end
```

## #post_recipient_to_list
Add a Single Recipient to a List.
```Ruby
recipient = {}
recipient['email'] = @email1
recipient['last_name'] = @last_name1
recipient['custom_field_name'] = 'pet'
recipient = @client.post_recipient(recipient)
client.post_recipient_to_list(list_id: list.id, recipient_id: recipient.id)
```
With block call:
```Ruby
recipient = {}
recipient['email'] = @email1
recipient['last_name'] = @last_name1
recipient['custom_field_name'] = 'pet'
recipient = client.post_recipient(recipient)
client.post_recipient_to_list(
  list_id: list.id, recipient_id: recipient.id
) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPCreated
end
```
