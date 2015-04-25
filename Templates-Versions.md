# [Versions](https://sendgrid.com/docs/API_Reference/Web_API_v3/Template_Engine/versions.html)
## #post_version
Create a new version
```Ruby
factory = SendGrid4r::VersionFactory.new
ver = factory.create(name: 'version_name')
new_ver = client.post_version(template.id, ver)
puts new_ver.id             # => String
puts new_ver.name           # => 'version_name'
puts new_ver.subject        # => '<%subject%>'
puts new_ver.html_content   # => '<%body%>'
puts new_ver.plain_content  # => '<%body%>'
puts new_ver.active         # => 0/1
```
With block call:
```Ruby
factory = SendGrid4r::VersionFactory.new
ver = factory.create(name: 'version_name')
client.post_version(template.id, ver) do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates::Versions.create_version(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Templates::Versions::Version
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #activate_version
Activate a version.
```Ruby
ver = client.activate_version(template.id, version.id)
puts ver.active   # => 1
```
With block call:
```Ruby
client.activate_version(template.id, ver.id) do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates::Versions.create_version(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Templates::Versions::Version
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_version
Retrieve a specific version of template.
```Ruby
ver = client.get_version(template.id, version.id)
puts ver.id             # => String
puts ver.template_id    # => String
puts ver.active         # => 0/1
puts ver.name           # => 'version 1 name'
puts ver.html_content   # => '<%body%>'
puts ver.plain_content  # => '<%body%>'
puts ver.subject        # => '<%subject%>'
puts ver.update_at      # => '2014-03-19 18:56:33'
```
With block call:
```Ruby
client.get_version(template.id, ver.id) do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates::Versions.create_version(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Templates::Versions::Version
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_version
Edit a version.
```Ruby
edit_ver = client.get_version(template.id, ver.id)
ver = client.patch_version(template.id, ver.id, edit_ver)
puts ver.id             # => String
puts ver.template_id    # => String
puts ver.active         # => 0/1
puts ver.name           # => 'version 1 name'
puts ver.html_content   # => '<%body%>'
puts ver.plain_content  # => '<%body%>'
puts ver.subject        # => '<%subject%>'
puts ver.update_at      # => '2014-03-19 18:56:33'
```
With block call:
```Ruby
edit_ver = client.get_version(template.id, ver.id)
client.patch_version(template.id, ver.id, edit_ver) do |resp, req, res|
  resp =
    SendGrid4r::REST::Templates::Versions.create_version(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Templates::Versions::Version
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #delete_version
Delete a version.
```Ruby
client.delete_version(template.id, version.id)
```
With block call:
```Ruby
client.delete_version(template.id, ver.id) do |resp, req, res|
  puts req      # => RestClient::Request
  puts res      # => Net::HTTPNoContent
end
```
