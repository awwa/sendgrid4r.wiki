# Create a client instance

Create a SendGrid::Client instance for API call.  
There are 2 way for creating a instance.

## Recommended
Create a client instance with API Key.  
```Ruby
require 'sendgrid4r'
client = SendGrid4r::Client.new(api_key: 'api_key')
```

## Legacy
Create a client instance with username and password.
```Ruby
require 'sendgrid4r'
client = SendGrid4r::Client.new(username: 'user', password: 'pass')
```
