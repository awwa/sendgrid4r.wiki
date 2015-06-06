# [Groups](https://sendgrid.com/docs/API_Reference/Web_API_v3/Advanced_Suppression_Manager/groups.html)
## #post_group
Create a new suppression group.
```Ruby
new_group = client.post_group(name: 'group_name', description: 'group_desc')
puts new_group.name         # => 'group_name'
puts new_group.description  # => 'group_desc'
```
With block call:
```Ruby
client.post_group(
  name: 'group_name', description: 'group_desc'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Asm::Groups.create_group(
      JSON.parse(resp)
    )   # => SendGrid4r::REST::Asm::Groups::Group
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPCreated
end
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
With block call:
```Ruby
new_group.name = 'group_edit'
new_group.description = 'group_desc_edit'
client.patch_group(group_id: group.id, group: new_group) do |resp, req, res|
  resp =
    SendGrid4r::REST::Asm::Groups.create_group(
      JSON.parse(resp)
    )   # => SendGrid4r::REST::Asm::Groups::Group
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPOK
end
```

## #get_groups
Retrieve all suppression groups associated with your account.
```Ruby
groups = client.get_groups
groups.each do |group|
  puts group.id                 # => Fixnum
  puts group.name               # => 'Newsletters'
  puts group.description        # => 'Our monthly newsletter.'
  puts group.last_email_sent_at # => '2014-09-04 01:34:43'
  puts group.unsubscribes       # => Fixnum
end
```
With block call:
```Ruby
client.get_groups do |resp, req, res|
  resp =
    SendGrid4r::REST::Asm::Groups.create_groups(
      JSON.parse(resp)
    )   # => Array
  resp.each do |group|
    puts group  # => SendGrid4r::REST::Asm::Groups::Group
  end
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPOK
end
```

## #get_group
Get information on a single suppression group.
```Ruby
group = client.get_group(group_id: 100)
puts group.id                 # => Fixnum
puts group.name               # => 'Newsletters'
puts group.description        # => 'Our monthly newsletter.'
puts group.last_email_sent_at # => '2014-09-04 01:34:43'
puts group.unsubscribes       # => Fixnum
```
With block call:
```Ruby
client.get_group(group_id: 100) do |resp, req, res|
  resp =
    SendGrid4r::REST::Asm::Groups.create_group(
      JSON.parse(resp)
    )   # => SendGrid4r::REST::Asm::Groups::Group
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPOK
end
```

## #delete_group
Delete a suppression group.
```Ruby
client.delete_group(group_id: 100)
```
With block call:
```Ruby
@client.delete_group(group_id: 100) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```
