# [Versions](https://sendgrid.com/docs/API_Reference/Web_API_v3/Template_Engine/versions.html)
## #post_version
Create a new version
```Ruby
factory = SendGrid4r::VersionFactory.new
ver1 = factory.create("version1_name")
ver1 = client.post_version(template_id, ver1)
puts ver1.name          # => "version1_name"
puts ver1.subject       # => "<%subject%>"
puts ver1.html_content  # => "<%body%>"
puts ver1.plain_content # => "<%body%>"
puts ver1.active        # => 1

ver2 = factory.create("version2_name", "<%subject%> ver2", "<%body%> ver2", "<%body%> ver2", 1)
ver2 = client.post_version(template_id, ver2)
```

## #activate_version
Activate a version.
```Ruby
ver = client.activate_version(template_id, version_id)
puts ver.id
puts ver.template_id
puts ver.active
puts ver.name
puts ver.html_content
puts ver.plain_content
puts ver.subject
puts ver.updated_at
```

## #get_version
Retrieve a specific version of template.
```Ruby
ver = client.get_version(template_id, version_id)
puts ver.id
puts ver.template_id
puts ver.active
puts ver.name
puts ver.html_content
puts ver.plain_content
puts ver.subject
puts ver.update_at
```

## #patch_version
Edit a version.
```Ruby
edit_ver = client.get_version(template_id, version_id)
edit_ver.name = "edit_version"
edit_ver.subject = "edit<%subject%>edit"
edit_ver.html_content = "edit<%body%>edit"
edit_ver.plain_content = "edit<%body%>edit"
edit_ver.active = 0
new_ver = client.patch_version(template_id, version_id, edit_ver)
puts new_ver.id
puts new_ver.template_id
puts new_ver.active
puts new_ver.name
puts new_ver.html_content
puts new_ver.plain_content
puts new_ver.subject
puts new_ver.update_at
```

## #delete_version
Delete a version.
```Ruby
client.delete_version(template_id, version_id)
```
