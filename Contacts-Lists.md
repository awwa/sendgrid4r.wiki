# [Lists](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Lists)
## #post_list
Add a Single List.
```Ruby
list = client.post_list(name: 'new_list')
puts list.id              # => Fixnum
puts list.name            # => 'new_list'
puts list.recipient_count # => Fixnum
```

## #get_lists
Read all Lists.
```Ruby
lists = client.get_lists
lists.lists.each do |list|
  puts list.id              # => Fixnum
  puts list.name            # => 'new_list'
  puts list.recipient_count # => Fixnum
```

## #get_list
Get a Single List.
```Ruby
list = client.get_list(list_id: list.id)
puts list.id              # => Fixnum
puts list.name            # => 'new_list'
puts list.recipient_count # => Fixnum
```

## #patch_list
Update a Single List.
```Ruby
edit_list = client.patch_list(list_id: list.id, name: 'edit_list')
puts edit_list.id   # => Fixnum
puts edit_list.name # => 'edit_list'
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
  puts recipient.id           # => 'am9uZXNAZXhhbXBsZS5jb20='
  puts recipient.last_clicked # => nil
  puts recipient.emailed      # => nil
  puts recipient.name         # => nil
  puts recipient.opened       # => nil
  puts recipient.updated_at   # => Time
end
```

## #delete_recipient_from_list
Delete a Single Recipient from a Single List.
```Ruby
client.delete_recipient_from_list(
  list_id: list.id, recipient_id: 'am9uZXNAZXhhbXBsZS5jb20='
)
```

## #delete_list
Delete a Single List.
```Ruby
client.delete_list(list_id: list.id)
```

## #delete_lists
Delete Multiple lists.
```Ruby
list_ids = [list1.id, list2.id]
client.delete_lists(list_ids: list_ids)
```

## #post_recipients_to_list
Add Multiple Recipients to a Single List.
```Ruby
recipient1 = {}
recipient1['email'] = 'jones@example.com'
recipient1['last_name'] = 'Jones'
recipient1['pet'] = 'Fluffy'
recipient2 = {}
recipient2['email'] = 'miller@example.com'
recipient2['last_name'] = 'Miller'
recipient2['pet'] = 'FrouFrou'
result = client.post_recipients(params: [recipient1, recipient2])
client.post_recipients_to_list(list_id: list.id, recipients: result.persisted_recipients)
```

## #post_recipient_to_list
Add a Single Recipient to a List.
```Ruby
recipient = {}
recipient['email'] = 'jones@example.com'
recipient['last_name'] = 'Jones'
recipient['pet'] = 'Fluffy'
result = client.post_recipients(params: [recipient])
recipient_id = result.persisted_recipients[0]
client.post_recipient_to_list(list_id: list.id, recipient_id: recipient_id)
```
