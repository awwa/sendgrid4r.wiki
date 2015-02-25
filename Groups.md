# [Groups](https://sendgrid.com/docs/API_Reference/Web_API_v3/Advanced_Suppression_Manager/groups.html)
## POST
Create a new suppression group.
```Ruby
new_group = client.post_group("group_name", "group_desc")
```

## GET
Retrieve all suppression groups associated with your account.
```Ruby
groups = client.get_groups
groups.each do |group|
  puts group.id                 # => 100
  puts group.name               # => "Newsletters"
  puts group.description        # => "Our monthly newsletter."
  puts group.last_email_sent_at # => "2014-09-04 01:34:43"
  puts group.unsubscribes       # => 400
end
```

## GET
Get information on a single suppression group.
```Ruby
group = client.get_group(100)
puts group.id                 # => 100
puts group.name               # => "Newsletters"
puts group.description        # => "Our monthly newsletter."
puts group.last_email_sent_at # => "2014-09-04 01:34:43"
puts group.unsubscribes       # => 400
```

## PATCH
Update a suppression group.
```Ruby
new_group.name = "group_edit"
new_group.description = "group_desc_edit"
client.patch_group(new_group.id, new_group)
```

## DELETE
Delete a suppression group.
```Ruby
client.delete_group(100)
```
