# [IP Pools](https://sendgrid.com/docs/API_Reference/Web_API_v3/IP_Management/ip_pools.html)
## #post_pool
Create an IP pool.
```Ruby
pool = client.post_pool(name: 'name')
puts pool.name        # => 'marketing'
```

## #get_pools
List all IP pools.
```Ruby
pools = client.get_pools
pools.each do |pool|
  puts pool.name      # => 'test1'
end
```

## #get_pool
List the IPs in a specified pool.
```Ruby
pool = client.get_pool(name: 'name')
puts pool.name        # => 'name'
puts pool.ips.inspect # => ['167.89.21.3']
```

## #put_pool
Update an IP pool’s name
```Ruby
client.put_pool(name: 'name', new_name: 'new_pool_name')
puts pool.name        # => 'new_pool_name'
```

## #delete_pool
Delete an IP pool.
```Ruby
client.delete_pool(name: 'name')
```
