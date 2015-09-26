# [Domains](https://sendgrid.com/docs/API_Reference/Web_API_v3/Whitelabel/domains.html)
## #get_domains
List all Domains
```Ruby
domains = client.get_wl_domains(
  limit: 100, offset: 0, exclude_subusers: true, username: 'subuser',
  domain: 'example.com'
)
domains.each do |domain|
  # domain is SendGrid4r::REST::Whitelabel::Domains::Domain
  puts domain.id          # => 1
  puts domain.domain      # => 'example.com'
  puts domain.subdomain   # => 'mail'
  puts domain.username    # => 'john@example.com'
  puts domain.user_id     # => 7
  puts domain.ips         # => Array
  puts domain.custom_spf  # => true/false
  puts domain.default     # => true/false
  puts domain.legacy      # => true/false
  puts domain.automatic_security  # => true/false
  puts domain.valid       # => true/false

  puts domain.dns.mail_cname.host   # => 'mail.example.com'
  puts domain.dns.mail_cname.type   # => 'cname'
  puts domain.dns.mail_cname.data   # => 'u7.wl.sendgrid.net'
  puts domain.dns.mail_cname.valid  # => true/false

  puts domain.dns.spf.host          # => 'example.com'
  puts domain.dns.spf.type          # => 'txt'
  puts domain.dns.spf.data          # => 'v=spf1 include:u7.wl.sendgrid.net -all'
  puts domain.dns.spf.valid         # => true/false

  puts domain.dns.dkim1.host        # => 's1._domainkey.example.com'
  puts domain.dns.dkim1.type        # => 'cname'
  puts domain.dns.dkim1.data        # => 's1._domainkey.u7.wl.sendgrid.net'
  puts domain.dns.dkim1.valid       true/false

  puts domain.dns.dkim2.host        # => 's2._domainkey.example.com'
  puts domain.dns.dkim2.type        # => 'cname'
  puts domain.dns.dkim2.data        # => 's2._domainkey.u7.wl.sendgrid.net'
  puts domain.dns.dkim2.valid       true/false
end
```

## #post_domain
Create a Domain
```Ruby
domain = client.post_wl_domain(domain: 'example.com', subdomain: 'mail')
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```

## #get_domain
Retrieve a Domain
```Ruby
domain = client.get_wl_domain(id: 1)
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```

## #patch_domain
Update a Domain
```Ruby
domain = client.patch_wl_domain(
  id: 1, domain: 'example.com', subdomain: 'mail'
)
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```

## #delete_domain
Delete a Domain
```Ruby
client.delete_wl_domain(id: 1)
```

## #get_default_domain
Default Domain
```Ruby
domain = client.get_default_wl_domain(domain: 'example.com')
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```

## #add_ip_to_domain
Add an IP to a Domain
```Ruby
domain = client.add_ip_to_wl_domain(id: 1, ip: 'xx.xx.xx.xx')
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```

## #remove_ip_from_domain
Remove an IP from a Domain
```Ruby
domain = client.remove_ip_from_wl_domain(id: 1, ip: 'xx.xx.xx.xx')
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```

## #validate_domain
Validate Domain
```Ruby
result = client.validate_wl_domain(id: 1)
# result is SendGrid4r::REST::Whitelabel::Domains::Result
```

## #get_associated_wl_domain
List Associated Domain
```Ruby
domain = client.get_associated_wl_domain(username: 'subusername')
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```

## #disassociate_wl_domain
Disassociate Domain
```Ruby
client.disassociate_wl_domain(username: 'subusername')
```

## #associate_wl_domain
Associate Domain
```Ruby
domain = client.associate_wl_domain(id: 1, username: 'subusername')
# domain is SendGrid4r::REST::Whitelabel::Domains::Domain
```
