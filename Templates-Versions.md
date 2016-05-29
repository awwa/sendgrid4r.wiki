# [Versions](https://sendgrid.com/docs/API_Reference/Web_API_v3/Template_Engine/versions.html)
## #post_version
Create a new version with a subject tag and a body tag
```Ruby
factory = SendGrid4r::VersionFactory.new
ver = factory.create(name: 'version_name')
new_ver = client.post_version(template_id: template.id, version: ver)
puts new_ver.id             # => String
puts new_ver.name           # => 'version_name'
puts new_ver.subject        # => '<%subject%>'
puts new_ver.html_content   # => '<%body%>'
puts new_ver.plain_content  # => '<%body%>'
puts new_ver.active         # => 0/1
```

Create a new version without a subject tag and a body tag
```Ruby
factory = SendGrid4r::VersionFactory.new
ver = factory.create(
  name: 'version_name',
  subject: 'Hello',
  html_content: '<p>This is the body.</p>',
  plain_content: 'This is the body.'
)
new_ver = client.post_version(template_id: template.id, version: ver)
puts new_ver.id             # => String
puts new_ver.name           # => 'version_name'
puts new_ver.subject        # => 'Hello'
puts new_ver.html_content   # => '<p>This is the body.</p>'
puts new_ver.plain_content  # => 'This is the body.'
puts new_ver.active         # => 0/1
```

## #activate_version
Activate a version.
```Ruby
ver = client.activate_version(
  template_id: template.id, version_id: version.id
)
puts ver.active   # => 1
```

## #get_version
Retrieve a specific version of template.
```Ruby
ver = client.get_version(
  template_id: template.id, version_id: version.id
)
puts ver.id             # => String
puts ver.template_id    # => String
puts ver.active         # => 0/1
puts ver.name           # => 'version 1 name'
puts ver.html_content   # => '<%body%>'
puts ver.plain_content  # => '<%body%>'
puts ver.subject        # => '<%subject%>'
puts ver.update_at      # => '2014-03-19 18:56:33'
```

## #patch_version
Edit a version.
```Ruby
edit_ver = client.get_version(
  template_id: template.id, version_id: ver.id
)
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

## #delete_version
Delete a version.
```Ruby
client.delete_version(
  template_id: template.id, version_id: version.id
)
```
