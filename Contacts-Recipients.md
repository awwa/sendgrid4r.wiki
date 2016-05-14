# [Recipients](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Recipients)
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
  puts recipient.id             # => 'am9uZXNAZXhhbXBsZS5jb20='
  puts recipient.last_clicked   # => nil
  puts recipient.last_emailed   # => nil
  puts recipient.last_name      # => 'Jones'
  puts recipient.last_opened    # => nil
  puts recipient.updated_at     # => Fixnum
end
```

## #get_recipients_count
Get a count of recipients.
```Ruby
puts client.get_recipients_count  # => Fixnum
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
  puts recipient.id             # => 'am9uZXNAZXhhbXBsZS5jb20='
  puts recipient.last_clicked   # => nil
  puts recipient.last_emailed   # => nil
  puts recipient.last_name      # => 'Jones'
  puts recipient.last_opened    # => nil
  puts recipient.updated_at     # => Fixnum
end
```

## #get_recipient
List a Single Recipient.
```Ruby
recipient = client.get_recipient(recipient_id: 'am9uZXNAZXhhbXBsZS5jb20=')
puts recipient.created_at     # => Fixnum
recipient.custom_fields.each do |field|
  puts field.id     # => Fixnum
  puts field.name   # => 'birthday'
  puts field.type   # => 'text'/'date'/'number'
end
puts recipient.email          # => 'jones@example.com'
puts recipient.first_name     # => 'Jones'
puts recipient.id             # => 'am9uZXNAZXhhbXBsZS5jb20='
puts recipient.last_clicked   # => nil
puts recipient.last_emailed   # => nil
puts recipient.last_name      # => 'Jones'
puts recipient.last_opened    # => nil
puts recipient.updated_at     # => Fixnum
```

## #get_lists_recipient_belong
List the recipient lists to which the recipient belongs.
```Ruby
lists = client.get_lists_recipient_belong(recipient_id: 'am9uZXNAZXhhbXBsZS5jb20=')
lists.lists.each do |list|
  puts list.id              # => Fixnum
  puts list.name            # => 'listname'
  puts list.recipient_count # => Fixnum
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
result = client.post_recipients(params: params)
puts result.error_count   # => Fixnum
result.error_indices.each do |index|
  puts index              # => Fixnum
end
result.errors.each do |error|
  puts error.error_indices# => Array
  puts error.message      # => String
end
puts result.new_count     # => Fixnum
puts result.persisted_recipients.do |recipient_id|
  puts recipient_id       # => String
end
puts result.updated_count # => Fixnum
```

## #get_recipients_by_id
Get Multiple Recipients.
```Ruby
recipient_ids = ['am9uZXNAZXhhbXBsZS5jb20=', 'bWlsbGVyQGV4YW1wbGUuY29t']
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
  puts recipient.id             # => 'am9uZXNAZXhhbXBsZS5jb20='
  puts recipient.last_clicked   # => nil
  puts recipient.last_emailed   # => nil
  puts recipient.last_name      # => 'Jones'
  puts recipient.last_opened    # => nil
  puts recipient.updated_at     # => Fixnum
end
```

## #delete_recipient
Delete a Recipient.
```Ruby
client.delete_recipient(recipient_id: 'jones@example.com')
```

## #delete_recipients
Delete Multiple Recipients.
```Ruby
recipient_ids = ['am9uZXNAZXhhbXBsZS5jb20=', 'bWlsbGVyQGV4YW1wbGUuY29t']
client.delete_recipients(emails: recipient_ids)
```
