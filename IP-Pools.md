# [IP Pools](https://sendgrid.com/docs/API_Reference/Web_API_v3/IP_Management/ip_pools.html)
## POST
Create an IP pool.
```Ruby
pool = client.post_pool("name")
puts pool.name        # => "marketing"
```

## GET
List all IP pools.
```Ruby
pools = client.get_pools
pools.each do |pool|
  puts pool.name      # => "test1"
end
```

## GET
List the IPs in a specified pool.
```Ruby
pool = client.get_pool("name")
puts pool.name        # => "name"
puts pool.ips.inspect # => ["167.89.21.3"]
```

## PUT
Update an IP pool’s name
```Ruby
client.put_pool("name", "new_pool_name")
puts pool.name        # => "new_pool_name"
```

## DELETE
Delete an IP pool.
```Ruby
client.delete_pool("name")
```
