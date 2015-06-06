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
With block call:
```Ruby
client.get_ips do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Addresses.create_addresses(
      JSON.parse(resp)
    )
  puts resp   # => Array
  resp.each do |address|
    puts address # => SendGrid4r::REST::Ips::Addresses::Address
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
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
With block call:
```Ruby
client.get_ips_assigned do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Addresses.create_addresses(
      JSON.parse(resp)
    )
  puts resp   # => Array
  resp.each do |address|
    puts address # => SendGrid4r::REST::Ips::Addresses::Address
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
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
With block call:
```Ruby
client.get_ip(ip: 'xxx.xxx.xxx.xxx') do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Addresses.create_address(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Ips::Addresses::Address
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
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
With block call:
```Ruby
@client.post_ip_to_pool(
  pool_name: 'pool_name', ip: 'xxx.xxx.xxx.xxx'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Addresses.create_address(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Ips::Addresses::Address
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #delete_ip_from_pool
Remove an IP address from a pool.
```Ruby
client.delete_ip_from_pool(pool_name: 'pool_name', ip: 'xxx.xxx.xxx.xxx')
```
With block call:
```Ruby
client.delete_ip_from_pool(
  pool_name: 'pool_name', ip: 'xxx.xxx.xxx.xxx'
) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```
