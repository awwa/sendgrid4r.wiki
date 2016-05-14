# [IPs](https://sendgrid.com/docs/API_Reference/Web_API_v3/Whitelabel/ips.html)
## #get_wl_ips
List all IPs
```Ruby
ips = client.get_wl_ips(
  limit: 100, offset: 0, exclude_subusers: true, username: 'subuser',
  domain: 'example.com'
)
ips.each do |ip|
  puts ip.id        # => 123
  puts ip.ip        # => '192.168.1.2'
  puts ip.rdns      # => 'o1.email.example.com'
  puts ip.users     # => []
  puts ip.subdomain # => 'email'
  puts ip.domain    # => 'example.com'
  puts ip.valid     # => true/false
  puts ip.legacy    # => true/false

  puts ip.a_record.valid  # => true/false
  puts ip.a_record.type   # => 'a'
  puts ip.a_record.host   # => 'o1.email.example.com'
  puts ip.a_record.data   # => '192.168.1.2'
end
```

## #post_wl_ip
Create an IP
```Ruby
ip = client.post_wl_ip(
  ip: '192.168.1.2', subdomain: 'email', domain: 'example.com'
)
puts ip.id        # => 123
puts ip.ip        # => '192.168.1.2'
puts ip.rdns      # => 'o1.email.example.com'
puts ip.users     # => []
puts ip.subdomain # => 'email'
puts ip.domain    # => 'example.com'
puts ip.valid     # => true/false
puts ip.legacy    # => true/false

puts ip.a_record.valid  # => true/false
puts ip.a_record.type   # => 'a'
puts ip.a_record.host   # => 'o1.email.example.com'
puts ip.a_record.data   # => '192.168.1.2'
```

## #get_wl_ip
Retrieve an IP
```Ruby
ip = client.get_wl_ip(id: 123)
puts ip.id        # => 123
puts ip.ip        # => '192.168.1.2'
puts ip.rdns      # => 'o1.email.example.com'
puts ip.users     # => []
puts ip.subdomain # => 'email'
puts ip.domain    # => 'example.com'
puts ip.valid     # => true/false
puts ip.legacy    # => true/false

puts ip.a_record.valid  # => true/false
puts ip.a_record.type   # => 'a'
puts ip.a_record.host   # => 'o1.email.example.com'
puts ip.a_record.data   # => '192.168.1.2'
```

## #delete_wl_ip
Delete an IP
```Ruby
client.delete_wl_ip(id: 123)
```

## #validate_wl_ip
Validate an IP
```Ruby
result = client.validate_wl_ip(id: 123)
puts result.id    # => 123
puts result.valid #{ => true/false
puts result.validation_results.a_record.valid   # => true/false
puts result.validation_results.a_record.reason  # => String
```
