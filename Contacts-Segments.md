# [Segments](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api.html#-Segments)
## #post_segment
Create a segment.
```Ruby
condition_factory = SendGrid4r::Factory::ConditionFactory.new
condition = factory.create(
  field: 'last_name',
  value: 'Miller',
  operator: 'eq',
  and_or: ''
)
segment_factory = SendGrid4r::Factory::SegmentFactory.new
params = segment_factory.create(
  name: 'segment_name', conditions: [condition]
)
segment = client.post_segment(params: params)
puts segment.id               # => Fixnum
puts segment.name             # => 'segement_name'
puts segment.list_id          # => nil
puts segment.recipient_count  # => Fixnum
segment.conditions.each do |condition|
  puts condition.field        # => 'last_name'
  puts condition.value        # => 'Miller'
  puts condition.operator     # => 'eq'
  puts condition.and_or       # => nil
end
```

## #get_segments
List all segments.
```Ruby
segments = client.get_segments
segments.segments.each do |segment|
  puts segment.id           # => Fixnum
  puts segment.name         # => 'Last Name Miller'
  puts segment.list_id      # => nil
  segment.conditions.each do |condition|
    puts condition.field    # => 'last_name'
    puts condition.value    # => 'Miller'
    puts condition.operator # => 'eq'
    puts condition.and_or   # => ''
  end
  puts segment.recipient_count  # => Fixnum
end
```

## #get_segment
List single segment.
```Ruby
segment = client.get_segment(segment_id: segment.id)
puts segment.id               # => Fixnum
puts segment.name             # => 'segement_name'
puts segment.list_id          # => nil
puts segment.recipient_count  # => Fixnum
segment.conditions.each do |condition|
  puts condition.field        # => 'last_name'
  puts condition.value        # => 'Miller'
  puts condition.operator     # => 'eq'
  puts condition.and_or       # => nil
end
```

## #put_segment
Update a single segment.
```Ruby
condition_factory = SendGrid4r::Factory::ConditionFactory.new
edit_condition = factory.create(
  field: 'last_name',
  value: 'Miller',
  operator: 'eq',
  and_or: ''
)
segment_factory = SendGrid4r::Factory::SegmentFactory.new
edit_params = segment_factory.create(
  name: 'edit_segment_name', conditions: [edit_condition]
)
segment = @client.put_segment(segment_id: segment.id, params: edit_params)
puts segment.id               # => Fixnum
puts segment.name             # => 'segement_name'
puts segment.list_id          # => nil
puts segment.recipient_count  # => Fixnum
segment.conditions.each do |condition|
  puts condition.field        # => 'last_name'
  puts condition.value        # => 'Miller'
  puts condition.operator     # => 'eq'
  puts condition.and_or       # => nil
end
```

## #get_recipients_from_segment
List the Recipients from a Single Segment.
```Ruby
recipients = client.get_recipients_from_segment(segment_id: segment.id)
recipients.recipients.each do |recipient|
  puts recipient.created_at   # => Time
  puts recipient.email        # => 'e@example.com'
  puts recipient.first_name   # => 'Ed'
  puts recipient.id           # => 'e@example.com'
  puts recipient.last_clicked # => nil
  puts recipient.emailed      # => nil
  puts recipient.name         # => nil
  puts recipient.opened       # => nil
  puts recipient.updated_at   # => Time
end
```
List Recipients from a single segment according to limit and offset.
```Ruby
recipients = client.get_recipients_from_segment(
  segment_id: segment.id, limit: 100, offset: 0)
recipients.recipients.each do |recipient|
  puts recipient.created_at   # => Time
  puts recipient.email        # => 'e@example.com'
  puts recipient.first_name   # => 'Ed'
  puts recipient.id           # => 'e@example.com'
  puts recipient.last_clicked # => nil
  puts recipient.emailed      # => nil
  puts recipient.name         # => nil
  puts recipient.opened       # => nil
  puts recipient.updated_at   # => Time
end
```

## #delete_segment
Delete a Single Segment.
```Ruby
client.delete_segment(segment_id: segment.id)
```
