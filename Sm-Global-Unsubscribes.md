# [Global Unsubscribes](https://sendgrid.com/docs/API_Reference/Web_API_v3/Suppression_Management/global_suppressions.html)
## #get_global_unsubscribes
List all globally unsubscribed email addresses
```Ruby
global_unsubscribes = @client.get_global_unsubscribes
global_unsubscribes.each do |global_unsubscribe|
  puts global_unsubscribe.created # => Time
  puts global_unsubscribe.email   # 'email1@address.com'
end
```

## #post_global_unsubscribes
Add recipient emails to the global suppression group.

alias: #post_global_suppressed_emails
```Ruby
emails = client.post_global_suppressed_emails(
  recipient_emails: ['email1@address.com', 'email2@address.com', 'email3@address.com']
)
puts emails.recipient_emails  # => ['email1@address.com', 'email2@address.com', 'email3@address.com']
```

## #get_global_unsubscribe
Check if an address is in the global suppressions group.

alias: #get_global_suppressed_email
```Ruby
email = client.get_global_suppressed_email(email_address: 'email1@address.com')
puts email.recipient_email  # => 'email1@address.com'
```

## #delete_global_unsubscribe
Delete a recipient email from the global suppressions group.

alias: #delete_global_suppressed_email
```Ruby
client.delete_global_suppressed_email(email_address: 'email1@address.com')
```
