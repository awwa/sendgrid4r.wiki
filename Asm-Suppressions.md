# [Suppressions](https://sendgrid.com/docs/API_Reference/Web_API_v3/Advanced_Suppression_Manager/suppressions.html)
## #post_suppressed_emails
Add recipient emails to the suppressions list for a given group.
```Ruby
emails = client.post_suppressed_emails(
  group_id: group.id,
  recipient_emails: ['email1@address.com', 'email2@address.com']
)
puts emails.recipient_emails  # => ['email1@address.com', 'email2@address.com']
```

## #get_suppressed_emails
Retrieve suppressed emails for a group.
```Ruby
emails = client.get_suppressed_emails(group_id: 100)
emails.each do |email|
  puts email                    # => 'email@address.com'
end
```

## #get_suppressions
Get suppressions associated with a recipient email.
```Ruby
suppressions = client.get_suppressions(email_address: 'email@address.com')
suppressions.each do |suppression|
  puts suppression.id           # => Fixnum
  puts suppression.name         # => 'Weekly Newsletter'
  puts suppression.description  # => 'The weekly newsletter'
  puts suppression.suppressed   # => true/false
end
```

## #delete_suppressed_email
Delete a recipient email from the suppressions list for a given group.
```Ruby
client.delete_suppressed_email(
  group_id: 100, email_address: 'email1@address.com'
)
```
