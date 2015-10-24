# [Cancel Scheduled Sends](https://sendgrid.com/docs/API_Reference/Web_API_v3/cancel_schedule_send.html)
## #generate_batch_id
Generate Batch ID
```Ruby
scheduled_send = client.generate_batch_id
puts scheduled_send.batch_id  # => 'xxxxxx'
```

## #validate_batch_id
Validate whether or not a batch id is valid
```Ruby
scheduled_send = client.validate_batch_id(batch_id: batch_id)
puts scheduled_send.batch_id  # => 'xxxxxx'
```

## #post_scheduled_send
Cancel or pause a scheduled send
```Ruby
scheduled_send = client.post_scheduled_send(
  batch_id: batch_id, status: 'cancel'
)
scheduled_send = client.post_scheduled_send(
  batch_id: batch_id, status: 'pause'
)
puts scheduled_send.batch_id  # => 'xxxxxx'
puts scheduled_send.status    # => 'pause' or 'cancel'
```

## #get_scheduled_sends
Retrieve scheduled send
```Ruby
scheduled_sends = client.get_scheduled_sends
scheduled_sends.each do |scheduled_send|
  puts scheduled_send.batch_id
  puts scheduled_send.status
end
```

## #patch_scheduled_send
Update user scheduled send information
```Ruby
client.patch_scheduled_send(
  batch_id: batch_id, status: 'pause'
)
```

## #delete_scheduled_send
Delete a cancellation or pause of a scheduled send
```Ruby
client.delete_scheduled_send(batch_id: batch_id)
```
