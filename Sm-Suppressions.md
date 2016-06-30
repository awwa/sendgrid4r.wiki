# [Suppressions](https://sendgrid.com/docs/API_Reference/Web_API_v3/Suppression_Management/suppressions.html)
## #get_suppressions
Get all suppressions.
```Ruby
suppressions = @client.get_suppressions
suppressions.each do |suppression|
  suppression.email       # => 'email@address.com'
  suppression.group_id    # => 100
  suppression.group_name  # => 'Weekly Newsletter'
  suppression.created_at  # => Time
 end
```

## #get_groups_by_email
Retrieve all unsubscribe groups that the given email address has been added to.
```Ruby
groups = @client.get_groups_by_email(
  email_address: 'email@address.com'
)
groups.suppressions.each do |group|
  group.id          # => 100
  group.name        # => 'Weekly Newsletter'
  group.description # => 'The weekly newsletter'
  group.suppressed  # => true/false
  group.is_default  # => true/false
 end
```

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

## #delete_suppressed_email
Delete a recipient email from the suppressions list for a given group.
```Ruby
client.delete_suppressed_email(
  group_id: 100, email_address: 'email1@address.com'
)
```

## #search_suppressed_emails
Use this endpoint to determine if a given list of emails exists in the given suppression group.
```Ruby
emails = client.search_suppressed_emails(
  group_id: 100,
  recipient_emails: ['email1@address.com', 'email2@address.com']
)
emails.each do |email|
  puts email                    # => 'email@address.com'
end
```
