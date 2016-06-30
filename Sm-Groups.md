# [Groups](https://sendgrid.com/docs/API_Reference/Web_API_v3/Suppression_Management/groups.html)
## #post_group
Create a new suppression group.
```Ruby
new_group = client.post_group(
  name: 'group_name', description: 'group_desc', is_default: false
)
puts new_group.name         # => 'group_name'
puts new_group.description  # => 'group_desc'
puts new_group.is_default   # => false
```

## #patch_group
Update a suppression group.
```Ruby
new_group.name = 'group_edit'
new_group.description = 'group_desc_edit'
edit_group = client.patch_group(group_id: new_group.id, group: new_group)
puts edit_group.id            # => Fixnum
puts edit_group.name          # => 'group_edit'
puts edit_group.description   # => 'group_desc_edit'
puts edit_group.unsubscribes  # => Fixnum
```

## #get_groups
Retrieve all suppression groups associated with your account.
```Ruby
groups = client.get_groups(ids: [ 100, 200 ])
groups.each do |group|
  puts group.id                 # => Fixnum
  puts group.name               # => 'Newsletters'
  puts group.description        # => 'Our monthly newsletter.'
  puts group.last_email_sent_at # => nil
  puts group.is_default         # => true/false
  puts group.unsubscribes       # => Fixnum
end
```

## #get_group
Get information on a single suppression group.
```Ruby
group = client.get_group(group_id: 100)
puts group.id                 # => Fixnum
puts group.name               # => 'Newsletters'
puts group.description        # => 'Our monthly newsletter.'
puts group.last_email_sent_at # => nil
puts group.is_default         # => true/false
puts group.unsubscribes       # => Fixnum
```

## #delete_group
Delete a suppression group.
```Ruby
client.delete_group(group_id: 100)
```
