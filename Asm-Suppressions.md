# [Suppressions](https://sendgrid.com/docs/API_Reference/Web_API_v3/Advanced_Suppression_Manager/suppressions.html)
## #post_suppressed_emails
Add recipient emails to the suppressions list for a given group.
```Ruby
emails = client.post_suppressed_emails(group.id, ['email1@address.com', 'email2@address.com', 'email3@address.com'])
puts emails.recipient_emails  # => ['email1@address.com', 'email2@address.com', 'email3@address.com']
```

## #get_suppressions
Get suppressions associated with a recipient email.
```Ruby
suppressions = client.get_suppressions('email@address.com')
suppressions.each do |suppression|
  puts suppression.id           # => Fixnum
  puts suppression.name         # => 'Weekly Newsletter'
  puts suppression.description  # => 'The weekly newsletter'
  puts suppression.suppressed   # => true/false
end
```

## #get_suppressed_emails
Retrieve suppressed emails for a group.
```Ruby
emails = client.get_suppressed_emails(100)
emails.each do |email|
  puts email                    # => 'email@address.com'
end
```

## #delete_suppressed_email
Delete a recipient email from the suppressions list for a given group.
```Ruby
client.delete_suppressed_email(100, 'email1@address.com')
```
