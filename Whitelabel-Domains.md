# [Domains](https://sendgrid.com/docs/API_Reference/Web_API_v3/Whitelabel/domains.html)
## #get_wl_domains
List all Domains
```Ruby
domains = client.get_wl_domains
domains = client.get_wl_domains(
  limit: 100, offset: 0, exclude_subusers: true, username: 'subuser',
  domain: 'example.com'
)
domains.each do |domain|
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

  # automatic_security : true
  puts domain.dns.mail_cname.host   # => 'mail.example.com'
  puts domain.dns.mail_cname.type   # => 'cname'
  puts domain.dns.mail_cname.data   # => 'u7.wl.sendgrid.net'
  puts domain.dns.mail_cname.valid  # => true/false

  puts domain.dns.dkim1.host        # => 's1._domainkey.example.com'
  puts domain.dns.dkim1.type        # => 'cname'
  puts domain.dns.dkim1.data        # => 's1._domainkey.u7.wl.sendgrid.net'
  puts domain.dns.dkim1.valid       # => true/false

  puts domain.dns.dkim2.host        # => 's2._domainkey.example.com'
  puts domain.dns.dkim2.type        # => 'cname'
  puts domain.dns.dkim2.data        # => 's2._domainkey.u7.wl.sendgrid.net'
  puts domain.dns.dkim2.valid       # => true/false

  # automatic_security : false
  puts domain.dns.mail_server.valid   # => true/false
  puts domain_dns.mail_server.type    # => 'mx'
  puts domain_dns.mail_server.host    # => 'mail.example.com'
  puts domain_dns.mail_server.data    # => 'mx.sendgrid.net.'

  puts domain.dns.subdomain_spf.valid # => true/false
  puts domain.dns.subdomain_spf.type  # => 'txt'
  puts domain.dns.subdomain_spf.host  # => 'mail.example.com'
  puts domain.dns.subdomain_spf.data  # => 'v=spf1 include:sendgrid.net ~all'

  puts domain.dns.dkim.valid          # => true/false
  puts domain.dns.dkim.type           # => 'txt'
  puts domain.dns.dkim.host           # => 'm1._domainkey.example.com'
  puts domain.dns.dkim.data           # => 'k=rsa; t=s; p=...'
end
```

## #post_wl_domain
Create a Domain

### Automated security ON.
```Ruby
domain = client.post_wl_domain(
  domain: 'example.com', subdomain: 'mail'
)
domain = client.post_wl_domain(
  domain: 'example.com', subdomain: 'mail', username: 'subuser',
  automatic_security: true, default: true
)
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

puts domain.dns.dkim1.host        # => 's1._domainkey.example.com'
puts domain.dns.dkim1.type        # => 'cname'
puts domain.dns.dkim1.data        # => 's1._domainkey.u7.wl.sendgrid.net'
puts domain.dns.dkim1.valid       # => true/false

puts domain.dns.dkim2.host        # => 's2._domainkey.example.com'
puts domain.dns.dkim2.type        # => 'cname'
puts domain.dns.dkim2.data        # => 's2._domainkey.u7.wl.sendgrid.net'
puts domain.dns.dkim2.valid       # => true/false
```

### Automated security OFF.
```Ruby
domain = client.post_wl_domain(
  domain: 'example.com', subdomain: 'mail', username: 'subuser',
  automatic_security: false, custom_spf: false, default: true
)
domain = client.post_wl_domain(
  domain: 'example.com', subdomain: 'mail', username: 'subuser',
  automatic_security: false, custom_spf: true, ips: ['x.x.x.x'],
  default: true
)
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

puts domain.dns.mail_server.valid   # => true/false
puts domain_dns.mail_server.type    # => 'mx'
puts domain_dns.mail_server.host    # => 'mail.example.com'
puts domain_dns.mail_server.data    # => 'mx.sendgrid.net.'

puts domain.dns.subdomain_spf.valid # => true/false
puts domain.dns.subdomain_spf.type  # => 'txt'
puts domain.dns.subdomain_spf.host  # => 'mail.example.com'
puts domain.dns.subdomain_spf.data  # => 'v=spf1 include:sendgrid.net ~all'

puts domain.dns.dkim.valid          # => true/false
puts domain.dns.dkim.type           # => 'txt'
puts domain.dns.dkim.host           # => 'm1._domainkey.example.com'
puts domain.dns.dkim.data           # => 'k=rsa; t=s; p=...'
```

## #get_wl_domain
Retrieve a Domain
```Ruby
domain = client.get_wl_domain(id: 1)
```
see #get_wl_domains for details.

## #patch_wl_domain
Update a Domain
```Ruby
domain = client.patch_wl_domain(
  id: 1, domain: 'example.com', subdomain: 'mail'
)
```
see #get_wl_domains for details.

## #delete_wl_domain
Delete a Domain
```Ruby
client.delete_wl_domain(id: 1)
```

## #get_default_wl_domain
Default Domain
```Ruby
domain = client.get_default_wl_domain(domain: 'example.com')
```
see #get_wl_domains for details.

## #add_ip_to_wl_domain
Add an IP to a Domain
```Ruby
domain = client.add_ip_to_wl_domain(id: 1, ip: 'xx.xx.xx.xx')
```
see #get_wl_domains for details.

## #remove_ip_from_wl_domain
Remove an IP from a Domain
```Ruby
domain = client.remove_ip_from_wl_domain(id: 1, ip: 'xx.xx.xx.xx')
```
see #get_wl_domains for details.

## #validate_wl_domain
Validate Domain

### Automated security ON.
```Ruby
result = client.validate_wl_domain(id: 1)
puts result.valid   # => true/false
puts result.validation_results.mail_cname.valid   # => true/false
puts result.validation_results.mail_cname.reason  # String
puts result.validation_results.dkim1.valid        # => true/false
puts result.validation_results.dkim1.reason       # String
puts result.validation_results.dkim2.valid        # => true/false
puts result.validation_results.dkim2.reason       # String
```

### Automated security OFF.
```Ruby
result = client.validate_wl_domain(id: 2)
puts result.valid   # => true/false
puts result.validation_results.mail_server.valid    # => true/false
puts result.validation_results.mail_server.reason   # String
puts result.validation_results.subdomain_spf.valid  # => true/false
puts result.validation_results.subdomain_spf.reason # String
puts result.validation_results.dkim.valid           # => true/false
puts result.validation_results.dkim.reason          # String
```

## #get_associated_wl_domain
List Associated Domain
```Ruby
domain = client.get_associated_wl_domain(username: 'subusername')
```
see #get_wl_domains for details.

## #disassociate_wl_domain
Disassociate Domain
```Ruby
client.disassociate_wl_domain(username: 'subusername')
```

## #associate_wl_domain
Associate Domain
```Ruby
domain = client.associate_wl_domain(id: 1, username: 'subusername')
```
see #get_wl_domains for details.
