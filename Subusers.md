# [Subusers](https://sendgrid.com/docs/API_Reference/Web_API_v3/subusers.html)
## #get_subusers
List all Subusers for a parent.
```Ruby
subusers = client.get_subusers(limit: 100, offset: 0, username: 'subuser')
subusers.each do |subuser|
  puts subuser.id           # => Fixnum
  puts subuser.username     # => 'Test@example.com'
  puts subuser.email        # => 'Test@example.com'
end
```

## #post_subuser
Create Subuser
```Ruby
subuser = client.post_subuser(
  username: 'subuser',
  email: 'Test@example.com',
  password: 'password',
  ips: ['1.2.3.4']
)
puts subuser.username
puts subuser.email
puts subuser.password
subuser.ips.each do |ip|
  puts ip
end
```

## #patch_subuser
Enable/disable a subuser
```Ruby
client.patch_subuser(username: 'subusername', disabled: true)
```

## #delete_subuser
Delete a subuser
```Ruby
client.delete_subuser(username: 'subusername')
```

## #get_subuser_monitor
Retrieve monitor settings
```Ruby
monitor = client.get_subuser_monitor(
  username: 'subusername', email: 'test@example.com', frequency: 1
)
puts monitor.email      # => 'test@example.com'
puts monitor.frequency  # => 1
```

## #post_subuser_monitor
Create monitor settings
```Ruby
monitor = client.post_subuser_monitor(
  username: 'subusername', email: 'test@example.com', frequency: 1
)
puts monitor.email      # => 'test@example.com'
puts monitor.frequency  # => 1
```

## #put_subuser_monitor
Update monitor settings
```Ruby
monitor = client.put_subuser_monitor(
  username: 'subusername', email: 'test@example.com', frequency: 1
)
puts monitor.email      # => 'test@example.com'
puts monitor.frequency  # => 1
```

## #delete_subuser_monitor
Delete monitor settings
```Ruby
client.delete_subuser_monitor(username: 'subusername')
end
```

## #get_subuser_reputation
Retrieve Subuser Reputations
```Ruby
subusers = client.get_subuser_reputation(usernames: ['sub1', 'sub2'])
subusers.each do |subuser|
  puts subuser.username     # => 'Test@example.com'
  puts subuser.reputation   # => 99.9
end
```

## #put_subuser_assigned_ips
Update IPs assigned to a subuser
```Ruby
subuser = client.put_subuser_assigned_ips(username: 'subusername', ips: ['xx.xx.xx.xx', 'yy.yy.yy.yy'])
puts subuser.ips  # => Array
```
