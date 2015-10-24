# [Bounces](https://sendgrid.com/docs/API_Reference/Web_API_v3/bounces.html)
## #get_bounces
List all Bounces.
```Ruby
bounces = client.get_bounces
bounces.each do |bounce|
  puts bounce.created   # => Time
  puts bounce.email     # => 'Test@example.com'
  puts bounce.reason    # => '550 5.1.1 The email account that you tried to'
  puts bounce.status    # => '5.1.1'
end
```

## #delete_bounces
Delete bounces
```Ruby
client.delete_bounces(delete_all: true)
client.delete_bounces(emails: ['a1@bounce.com', 'a2@bounce.com'])
```

## #get_bounce
Get a bounce
```Ruby
bounce = client.get_bounce(email: 'a1@bounce.com')
puts bounce.created   # => Time
puts bounce.email     # => 'Test@example.com'
puts bounce.reason    # => '550 5.1.1 The email account that you tried to'
puts bounce.status    # => '5.1.1'
```

## #delete_bounce
Delete a bounce
```Ruby
client.delete_bounce(email: 'a1@bounce.com')
```
