# [IP Warmup](https://sendgrid.com/docs/API_Reference/Web_API_v3/IP_Management/ip_warmup.html)
## #get_warmup_ips
Get all IPs that are currently warming up.
```Ruby
warmup_ips = client.get_warmup_ips
warmup_ips.each do |warmup_ip|
  puts warmup_ip.ip         # => 'xxx.xxx.xxx.xxx'
  puts warmup_ip.start_date # => Time
end
```

## #get_warmup_ip
Get warmup status for a particular IP.
```Ruby
warmup_ip = client.get_warmup_ip(ip: 'xxx.xxx.xxx.xxx')
puts warmup_ip.ip         # => 'xxx.xxx.xxx.xxx'
puts warmup_ip.start_date # => Time
```

## #post_warmup_ip
Add an IP to warmup.
```Ruby
warmup_ip = client.post_warmup_ip(ip: 'xxx.xxx.xxx.xxx')
puts warmup_ip.ip         # => 'xxx.xxx.xxx.xxx'
puts warmup_ip.start_date # => Time
```

## #delete_warmup_ip
Remove an IP from warmup.
```Ruby
client.delete_warmup_ip(ip: 'xxx.xxx.xxx.xxx')
```
