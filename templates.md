# [Templates](https://sendgrid.com/docs/API_Reference/Web_API_v3/Template_Engine/templates.html)
## #post_template
Create a template
```Ruby
template = client.post_template('new_template_name')
puts template.id          # => String
puts template.name        # => 'new_template_name'
puts template.versions    # => Array
```
With block call:
```Ruby
client.post_template('new_template_name') do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates.create_template(
      JSON.parse(resp)
    )
  puts resp     # => SendGrid4r::REST::Templates::Template
  puts req      # => RestClient::Request
  puts res      # => Net::HTTPCreated
end
```

## #get_templates
Retrieve all templates.
```Ruby
templates = client.get_templates
templates.templates.each do |template|
  puts template.id        # => String
  puts template.name      # => 'new_template_name'
  template.versions.each do |ver| # => Array
    puts ver.id           # => String
    puts ver.template_id  # => String
    puts ver.active       # => 0/1
    puts ver.name         # => 'example version'
    puts ver.updated_at   # => '2014-05-22 20:05:21'
  end
end
```
With block call:
```Ruby
client.get_templates do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates.create_templates(
      JSON.parse(resp)
    )
  puts resp     # => SendGrid4r::REST::Templates::Templates
  puts req      # => RestClient::Request
  puts res      # => Net::HTTPOK
end
```

## #get_template
Retrieve a single template
```Ruby
template = client.get_template(template_id)
puts template.id          # => String
puts template.name        # => 'new_template_name'
template.versions.each do |ver|
  puts ver.id             # => String
  puts ver.user_id        # => Fixnum
  puts ver.template_id    # => String
  puts ver.active         # => 0/1
  puts ver.name           # => 'example version'
  puts ver.html_content   # => '<%body%><strong>Click to Reset</strong>'
  puts ver.plain_content  # => 'Click to Reset<%body%>'
  puts ver.subject        # => '<%subject%>'
  puts ver.updated_at     # => '2014-05-22 20:05:21'
end
```
With block call:
```Ruby
client.get_template(template.id) do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates.create_template(
      JSON.parse(resp)
    )
  puts resp     # => SendGrid4r::REST::Templates::Template
  puts req      # => RestClient::Request
  puts res      # => Net::HTTPOK
end
```

## #patch_template
Edit a template.
```Ruby
template = client.patch_template(template.id, 'edit_template_name')
puts template.id          # => String
puts template.name        # => 'edit_template_name'
puts template.versions    # => Array
```
With block call:
```Ruby
client.patch_template(
  template.id, 'edit_template_name'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates.create_template(
      JSON.parse(resp)
    )
  puts resp     # => SendGrid4r::REST::Templates::Template
  puts req      # => RestClient::Request
  puts res      # => Net::HTTPOK
end
```

### #delete_template
Delete a template.
```Ruby
client.delete_template(template_id)
```
With block call:
```Ruby
client.delete_template(template.id) do |resp, req, res|
  puts req      # => RestClient::Request
  puts res      # => Net::HTTPNoContent
end
```
