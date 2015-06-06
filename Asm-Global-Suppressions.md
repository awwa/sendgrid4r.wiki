# [Global Suppressions](https://sendgrid.com/docs/API_Reference/Web_API_v3/Advanced_Suppression_Manager/global_suppressions.html)
## #post_global_suppressed_emails
Add recipient emails to the global suppression group.
```Ruby
emails = client.post_global_suppressed_emails(
  recipient_emails: ['email1@address.com', 'email2@address.com', 'email3@address.com']
)
puts emails.recipient_emails  # => ['email1@address.com', 'email2@address.com', 'email3@address.com']
```
With block call:
```Ruby
client.post_global_suppressed_emails(
  recipient_emails: ['email1@address.com', 'email2@address.com', 'email3@address.com']
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Asm.create_recipient_emails(
      JSON.parse(resp)
    )   # => SendGrid4r::REST::Asm::RecipientEmails
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPCreated
end
```

## #get_global_suppressed_email
Check if an address is in the global suppressions group.
```Ruby
email = client.get_global_suppressed_email(email_address: 'email1@address.com')
puts email.recipient_email  # => 'email1@address.com'
```
With block call:
```Ruby
client.get_global_suppressed_email(
  email_address: 'email1@address.com'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Asm.create_recipient_email(
      JSON.parse(resp)
    )   # => SendGrid4r::REST::Asm::RecipientEmail
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPOK
end
```

## #delete_global_suppressed_email
Delete a recipient email from the global suppressions group.
```Ruby
client.delete_global_suppressed_email(email_address: 'email1@address.com')
```
With block call:
```Ruby
client.delete_global_suppressed_email(
  email_address: 'email1@address.com'
) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```
