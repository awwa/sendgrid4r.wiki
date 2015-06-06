# [IP Pools](https://sendgrid.com/docs/API_Reference/Web_API_v3/IP_Management/ip_pools.html)
## #post_pool
Create an IP pool.
```Ruby
pool = client.post_pool(name: 'name')
puts pool.name        # => 'marketing'
```
With block call:
```Ruby
client.post_pool(name: 'name') do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Pools.create_pool(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Ips::Pools::Pool
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #get_pools
List all IP pools.
```Ruby
pools = client.get_pools
pools.each do |pool|
  puts pool.name      # => 'test1'
end
```
With block call:
```Ruby
client.get_pools do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Pools.create_pools(
      JSON.parse(resp)
    )
  puts resp   # => Array
  resp.each do |pool|
    puts pool   # => SendGrid4r::REST::Ips::Pools::Pool
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_pool
List the IPs in a specified pool.
```Ruby
pool = client.get_pool(name: 'name')
puts pool.name        # => 'name'
puts pool.ips.inspect # => ['167.89.21.3']
```
With block call:
```Ruby
client.get_pool(name: 'name') do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Pools.create_pool(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Ips::Pools::Pool
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #put_pool
Update an IP pool’s name
```Ruby
client.put_pool(name: 'name', new_name: 'new_pool_name')
puts pool.name        # => 'new_pool_name'
```
With block call:
```Ruby
client.put_pool(name: 'name', new_name: 'new_pool_name') do |resp, req, res|
  resp =
    SendGrid4r::REST::Ips::Pools.create_pool(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Ips::Pools::Pool
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #delete_pool
Delete an IP pool.
```Ruby
client.delete_pool(name: 'name')
```
With block call:
```Ruby
client.delete_pool(name: 'name') do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```
