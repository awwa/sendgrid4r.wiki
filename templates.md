# [Templates](https://sendgrid.com/docs/API_Reference/Web_API_v3/Template_Engine/templates.html)
## #post_template
Create a template
```Ruby
template = client.post_template("new_template_name")
puts template.id
puts template.name
puts template.versions            # => Array
```

## #get_templates
Retrieve all templates.
```Ruby
templates = client.get_templates
templates.each do |template|
  puts template.id
  puts template.name
  template.versions.each do |ver|
    puts ver.id
    puts ver.template_id
    puts ver.active
    puts ver.name
    puts ver.updated_at
  end
end
```

## #patch_template
Edit a template.
```Ruby
template = client.patch_template(template_id, "edit_template_name")
puts template.id
puts template.name
puts template.versions
```

## #get_template
Retrieve a single template
```Ruby
template = client.get_template(template_id)
puts template.id
puts template.name
template.versions.each do |ver|
  puts ver.id
  puts ver.user_id
  puts ver.template_id
  puts ver.active
  puts ver.name
  puts ver.html_content
  puts ver.plain_content
  puts ver.subject
  puts ver.updated_at
end
```

### #delete_template
Delete a template.
```Ruby
client.delete_template(template_id)
```
