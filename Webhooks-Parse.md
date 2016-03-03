# [ParseApi](https://sendgrid.com/docs/API_Reference/Web_API_v3/Webhooks/parse.html)
## #get_parse_settings
Parse API Settings API manages the Parse API settings.
```Ruby
parse_settings = client.get_parse_settings
parse_settings.result.each do |parse_setting|
  puts parse_setting.url                  # => 'http://mydomain.com/parse'
  puts parse_setting.hostname             # => 'mail.mydomain.com'
  puts parse_setting.spam_check_outgoing  # => true/false
end
```
