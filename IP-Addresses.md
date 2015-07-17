# [IP Addresses](https://sendgrid.com/docs/API_Reference/Web_API_v3/IP_Management/ip_addresses.html)
## #get_ips
See a list of all IPs and the IPs, including warm up status and pools.
```Ruby
ips = client.get_ips
ips.each do |ip|
  puts ip.ip            # => 'xxx.xxx.xxx.xxx'
  puts ip.pools         # => ['new_test5']
  puts ip.warmup        # => true/false
  puts ip.start_date    # => Time
  puts ip.subusers      # => ['username1', 'username2']
  puts ip.rdns          # => '01.email.test.com'
end
```

## #get_ips_assigned
See only assigned IPs.
```Ruby
ips = client.get_ips_assigned
ips.each do |ip|
  puts ip.ip            # => 'xxx.xxx.xxx.xxx'
  puts ip.pools         # => ['new_test5']
  puts ip.warmup        # => true/false
  puts ip.start_date    # => Time
end
```

## #get_ip
See which pools an IP address belongs to.
```Ruby
ip_belong = client.get_ip(ip: 'xxx.xxx.xxx.xxx')
ip_belong.ips.each do |ip|
  puts ip.ip              # => '0.0.0.0'
  puts ip.start_date      # => Time
  puts ip.warmup          # => true/false
end
puts ip_belong.pool_name  # => 'test1'
```

## #post_ip_to_pool
Add an IP to a pool.
```Ruby
ip = client.post_ip_to_pool(pool_name: 'pool_name', ip: 'xxx.xxx.xxx.xxx')
puts ip.ip            # => 'xxx.xxx.xxx.xxx'
puts ip.pools         # => ['test1']
puts ip.start_date    # => Time
puts ip.warmup        # => true/false
```

## #delete_ip_from_pool
Remove an IP address from a pool.
```Ruby
client.delete_ip_from_pool(pool_name: 'pool_name', ip: 'xxx.xxx.xxx.xxx')
```
