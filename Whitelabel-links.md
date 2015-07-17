# [Links](https://sendgrid.com/docs/API_Reference/Web_API_v3/Whitelabel/links.html)
## #get_api_keys
List all API Keys belonging to the authenticated user.
```Ruby
api_keys = client.get_api_keys
api_keys.result do |api_key|
  puts api_key.name         # => 'A New Hope'
  puts api_key.api_key_id   # => 'xxxxxxxx'
  puts api_key.scope_set_id # => 'zzzzzzzz'
end
```

## #get_wl_links
List all Links
```Ruby
links = client.get_wl_links
links.each do |link|
  # link is SendGrid4r::REST::Whitelabel::Links::Link
  link.id         # => 1
  link.domain     # => 'example.com'
  link.subdomain  # => 'mail'
  link.username   # => 'john@example.com'
  link.user_id    # => 7
  link.default    # => true/false
  link.valid      # => true/false
  link.legacy     # => true/false

  link.dns.domain_cname.host  # => 'mail.example.com'
  link.dns.domain_cname.type  # => 'cname'
  link.dns.domain_cname.data  # => 'sendgrid.net'
  link.dns.domain_cname.valid # => true/false

  link.dns.owner_cname.host   # => '7.example.com'
  link.dns.owner_cname.type   # => 'cname'
  link.dns.owner_cname.data   # => 'sendgrid.net'
  link.dns.owner_cname.valid  # => true/false
end
```

## #post_wl_link
Create a Link
```Ruby
link = client.post_wl_link(domain: 'example.com', subdomain: 'mail')
# link is SendGrid4r::REST::Whitelabel::Links::Link
```

## #get_wl_link
Retrieve a Link
```Ruby
link = client.get_wl_link(id: 1)
# link is SendGrid4r::REST::Whitelabel::Links::Link
```

## #patch_wl_link
Update a Link
```Ruby
link = client.patch_wl_link(id: 1, default: true)
# link is SendGrid4r::REST::Whitelabel::Links::Link
```

## #delete_wl_link
Delete a Link
```Ruby
client.delete_wl_link(id: 1)
```

## #get_default_wl_link
Default Link
```Ruby
link = client.get_default_wl_link(domain: 'example.com')
# link is SendGrid4r::REST::Whitelabel::Links::Link
```

## #validate_link
Validate a Link
```Ruby
result = client.validate_wl_link(id: 1)
result is SendGrid4r::REST::Whitelabel::Links::Result
```

## #get_associated_wl_link
List Associated Link
```Ruby
link = client.get_associated_wl_link(username: 'subusername')
# link is SendGrid4r::REST::Whitelabel::Links::Link
```

## #disassociate_wl_link
Disassociate Link
```Ruby
client.disassociate_wl_link(username: 'subusername')
```

## #associate_wl_link
Associate Link
```Ruby
link = client.associate_wl_link(id: 1, username: 'subusername')
# link is SendGrid4r::REST::Whitelabel::Links::Link
```
