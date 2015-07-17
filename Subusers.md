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

## #get_subuser_reputation
```Ruby
subusers = client.get_subuser_reputation(usernames: ['subuser'])
expect(subusers).to be_a(Array)
subusers.each do |subuser|
  puts subuser.username   # => 'subuser'
  puts subuser.reputation # => 99.9
end
```

<!--
## #put_subuser_assigned_ips
```Ruby
subuser = client.put_subuser_assigned_ips(username: 'subuser')
subuser.ips.each do |ip|
  puts ip     # => '1.2.3.4'
end
```
With block call:
```Ruby
client.put_subuser_assigned_ips(
  username: 'subuser'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Subusers.create_subuser(JSON.parse(resp))
  resp.ips.each do |ip|
    puts ip   # => '1.2.3.4'
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
-->
