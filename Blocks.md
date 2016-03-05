# [Blocks](https://sendgrid.com/docs/API_Reference/Web_API_v3/blocks.html)
## #get_blocks
List all blocks.
```Ruby
blocks = client.get_blocks
blocks.each do |block|
  puts block.created   # => Time
  puts block.email     # => 'Test@example.com'
  puts block.reason    # => 'error dialing remote address: dial tcp 10.57.152.165:25: no route to host'
  puts block.status    # => '4.0.0'
end
```

## #delete_blocks
Delete blocks
```Ruby
client.delete_blocks(delete_all: true)
client.delete_blocks(emails: ['a1@block.com', 'a2@block.com'])
```

## #get_block
Get a block
```Ruby
block = client.get_block(email: 'a1@block.com')
puts block.created   # => Time
puts block.email     # => 'Test@example.com'
puts block.reason    # => 'error dialing remote address: dial tcp 10.57.152.165:25: no route to host'
puts block.status    # => '4.0.0'
```

## #delete_block
Delete a block
```Ruby
client.delete_block(email: 'a1@block.com')
```
