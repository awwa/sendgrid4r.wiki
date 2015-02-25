# [IP Addresses](https://sendgrid.com/docs/API_Reference/Web_API_v3/IP_Management/ip_addresses.html)
## POST
Add an IP to a pool.
```Ruby
ip = client.post_ip_to_pool("pool_name", "xxx.xxx.xxx.xxx")
puts ip.ip            # => "xxx.xxx.xxx.xxx"
puts ip.pools         # => ["test1"]
puts ip.start_date    # => 140961600
puts ip.warmup        # => true/false
```

## GET
See a list of all IPs and the IPs, including warm up status and pools.
```Ruby
ips = client.get_ips
ips.each do |ip|
  puts ip.ip            # => "xxx.xxx.xxx.xxx"
  puts ip.pools         # => ["new_test5"]
  puts ip.warmup        # => true/false
  puts ip.start_date    # => 1409616000
  puts ip.subusers      # => ["username1", "username2"]
  puts ip.rdns          # => "01.email.test.com"
end
```

## GET
See only assigned IPs.
```Ruby
ips = client.get_ips_assigned
ips.each do |ip|
  puts ip.ip            # => "xxx.xxx.xxx.xxx"
  puts ip.pools         # => ["new_test5"]
  puts ip.warmup        # => true/false
  puts ip.start_date    # => 1409616000
end
```

## GET
See which pools an IP address belongs to.
```Ruby
ip_belong = client.get_ip("xxx.xxx.xxx.xxx")
ip_belong.ips.each do |ip|
  puts ip.ip              # => "0.0.0.0"
  puts ip.start_date      # => 1409616000
  puts ip.warmup          # => true/false
end
puts ip_belong.pool_name  # => "test1"
```

## DELETE
Remove an IP address from a pool.
```Ruby
client.delete_ip_from_pool("pool_name", "xxx.xxx.xxx.xxx")
```
