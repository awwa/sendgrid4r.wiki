# [Invalid Emails](https://sendgrid.com/docs/API_Reference/Web_API_v3/invalid_emails.html)
## #get_invalid_emails
List all invalid emails.
```Ruby
invalid_emails = client.get_invalid_emails
invalid_emails.each do |invalid_email|
  puts invalid_email.created   # => Time
  puts invalid_email.email     # => 'Test@example.com'
  puts invalid_email.reason    # => 'Mail domain mentioned in email address is unknown'
end
```

## #delete_invalid_emails
Delete invalid emails
```Ruby
client.delete_invalid_emails(delete_all: true)
client.delete_invalid_emails(emails: ['a1@invalid_email.com', 'a2@invalid_email.com'])
```

## #get_invalid_email
Get an invalid email
```Ruby
invalid_email = client.get_invalid_email(email: 'a1@invalid_email.com')
puts invalid_email.created   # => Time
puts invalid_email.email     # => 'Test@example.com'
puts invalid_email.reason    # => 'Mail domain mentioned in email address is unknown'
```

## #delete_invalid_email
Delete an invalid email
```Ruby
client.delete_invalid_email(email: 'a1@invalid_email.com')
```
