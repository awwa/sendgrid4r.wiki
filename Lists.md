# [Lists](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Lists)
## POST
Add a Single List.
```Ruby
list = client.post_list('new_list')
puts list.id              # => Fixnum
puts list.name            # => 'new_list'
puts list.recipient_count # => 0
```

## GET
Read all Lists.
```Ruby
lists = client.get_lists
lists.each do |list|
  puts list.id              # => Fixnum
  puts list.name            # => 'new_list'
  puts list.recipient_count # => 0
```

## GET
Get a Single List.
```Ruby
list = client.get_list(list.id)
puts list.id              # => Fixnum
puts list.name            # => 'new_list'
puts list.recipient_count # => 0
```

## PATCH
Update a Single List.
```Ruby
edit_list = client.patch_list(list.id, 'edit_list')
puts edit_list.id   # => Fixnum
puts edit_list.name # => 'edit_list'
```

## DELETE
Delete a Single List.
```Ruby
client.delete_list(list.id)
```

## POST
Add Multiple Recipients to a Single List.
```Ruby
recipients = [@email1, @email2]
client.post_recipients_to_list(list.id, recipients)
```

## GET
List Recipients from a Single List.
```Ruby
limit = 100
offset = 0
recipients = client.get_recipients_from_list(list.id, limit, offset)
recipients.recipients.each do |recipient|
  puts recipient.created_at   # => 1422395108
  puts recipient.email        # => 'e@example.com'
  puts recipient.first_name   # => 'Ed'
  puts recipient.id           # => 'e@example.com'
  puts recipient.last_clicked # => nil
  puts recipient.emailed      # => nil
  puts recipient.name         # => nil
  puts recipient.opened       # => nil
  puts recipient.updated_at   # => 1422395108
end
```

## POST
Add a Single Recipient to a List.
```Ruby
client.post_recipient_to_list(list.id, 'e@example.com')
```

## DELETE
Delete a Single Recipient from a Single List.
```Ruby
client.delete_recipient_from_list(list.id, 'e@example.com')
```

## DELETE
Delete Multiple lists.
```Ruby
list_ids = [list1.id, list2.id]
client.delete_lists(list_ids)
```
