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
With block call:
```Ruby
client.get_warmup_ips do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Warmup.create_warmup_ips(
      JSON.parse(resp)
    )
  puts resp   # => Array
  resp.each do |warmup_ip|
    puts warmup_ip    # => SendGrid4r::REST::Ips::Warmup::WarmupIp
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_warmup_ip
Get warmup status for a particular IP.
```Ruby
warmup_ip = client.get_warmup_ip(ip: 'xxx.xxx.xxx.xxx')
puts warmup_ip.ip         # => 'xxx.xxx.xxx.xxx'
puts warmup_ip.start_date # => Time
```
With block call:
```Ruby
client.get_warmup_ip(ip: 'xxx.xxx.xxx.xxx') do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Warmup.create_warmup_ip(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Ips::Warmup::WarmupIp
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #post_warmup_ip
Add an IP to warmup.
```Ruby
warmup_ip = client.post_warmup_ip(ip: 'xxx.xxx.xxx.xxx')
puts warmup_ip.ip         # => 'xxx.xxx.xxx.xxx'
puts warmup_ip.start_date # => Time
```
With block call:
```Ruby
client.post_warmup_ip(ip: 'xxx.xxx.xxx.xxx') do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Warmup.create_warmup_ip(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Ips::Warmup::WarmupIp
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end

```

## #delete_warmup_ip
Remove an IP from warmup.
```Ruby
client.delete_warmup_ip(ip: 'xxx.xxx.xxx.xxx')
```
With block call:
```Ruby
client.delete_warmup_ip(ip: 'xxx.xxx.xxx.xxx') do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```
