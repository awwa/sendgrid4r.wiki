# [Send Mail](https://sendgrid.com/docs/API_Reference/Web_API_v3/Mail/index.html)
## #send
### Create an Address instance (mandatory)
```Ruby
# email: is an email address
# name: is display name (option)
to = SendGrid4r::Factory::MailFactory.create_address(
  email: 'to@example.com'
)
from = SendGrid4r::Factory::MailFactory.create_address(
  email: 'from@example.com'
)
cc = SendGrid4r::Factory::MailFactory.create_address(
  email: 'cc@example.com', name: 'Cc name'
)
bcc = SendGrid4r::Factory::MailFactory.create_address(
  email: 'bcc@example.com', name: 'Bcc name'
)
reply_to = SendGrid4r::Factory::MailFactory.create_address(
  email: 'replyto@example.com'
)
```

### Create a Personalization instance (mandatory)
```Ruby
# mandatory
# to: is an Array of address instances
per = SendGrid4r::Factory::MailFactory.create_personalization(to: [to])

# options
# subject: is a String
per.subject = 'This is the subject'
# bcc: is an Array of Address instances
per.bcc = [bcc]
# cc: is an Array of Address instances
per.cc = [cc]
# headers: is a Hash
per.headers = { 'X-CUSTOM' => 'X-VALUE' }
# substitutions: is a Hash
per.substitutions = {
  'subkey' => 'subvalue', 'sectionkey' => 'sectionkey'
}
# custom_args: is a Hash
per.custom_args = { 'CUSTOM' => 'value' }
# send_at: is a Time
per.send_at = Time.new(2015, 12, 12, 12, 34, 56)
```

### Create a content instance (mandatory)
```Ruby
# type: should be 'text/plain' for the text part
# value: is a body
plain = SendGrid4r::Factory::MailFactory.create_content(
  type: 'text/plain',
  value: "Hello! TEXT subkey"\
    "sectionkey\r\nhttps://www.google.com"
)
# type: should be 'text/html' for the html part
# value: is a body
html = SendGrid4r::Factory::MailFactory.create_content(
  type: 'text/html',
  value: '<h1>Hello! HTML subkey sectionkey</h1><br />'\
    '<a href="https://www.google.com">Google</a>'
)
```

### Create an attachment instance (option)
```Ruby
# mandatory
# Read the file in binary mode
binary = File.binread('/path/to/the/file.jpg')
# content: is a binary of the attachment
# filename: is a name of the attachment
attachment = SendGrid4r::Factory::MailFactory.create_attachment(
  content: binary, filename: 'example.csv'
)

# options
# type: is a type of the attachment
attachment.type = 'text/csv'
# disposition: is 'inline' or 'attachment'
attachment.disposition = 'inline'
# content_id: is a unique id that you specify for the attachment
attachment.content_id = 'ii_139db99fdb5c3704'
```

### Create a MailSettings instance (option)
```Ruby
mail_settings =
  SendGrid4r::Factory::MailFactory.create_mail_settings
# enable bcc with email
mail_settings.enable_bcc('bcc@example')
# disable bcc
mail_settings.disable_bcc
# enable bypass list management
mail_settings.enable_bypass_list_management
# disable bypass list management
mail_settings.disable_bypass_list_management
# enable footer with text and html footer content
mail_settings.enable_footer(
  'text footer', '<p>html footer</p>'
)
# disable footer
mail_settings.disable_footer
# enable sandbox mode
mail_settings.enable_sandbox_mode
# disable sandbox mode
mail_settings.disable_sandbox_mode
# enable spam check with threshold and post_to_url
mail_settings.enable_spam_check(
  10, 'http://post.url.example.com'
)
# disable spam check
mail_settings.disable_spam_check
```

### Create a TrackingSettings instance (option)
```Ruby
tracking =
  SendGrid4r::Factory::MailFactory.create_tracking_settings
# enable click tracking with enable_text
tracking.enable_click_tracking(true)
# disable click tracking
tracking.disable_click_tracking
# enable open tracking with substitution_tag
tracking.enable_open_tracking('open_tag')
# disable open tracking
tracking.disable_open_tracking
# enable subscription tracking with text, html and substitution_tag
tracking.enable_subscription_tracking('', '', 'tag')
# disable subscription tracking
tracking.disable_subscription_tracking
# enable google analytics with utm_source, utm_medium, utm_term, utm_content and utm_campaign
tracking.enable_ganalytics('', '', '', '', '')
# disable google analytics
tracking.disable_ganalytics
```

### Create a params instance (mandatory)
```Ruby
# personalizations: is an Array of Personalization instance
# from: is a Address instance
# content: is an Array of Content instances
params = SendGrid4r::Factory::MailFactory.create_params(
  personalizations: [per], from: from, subject: 'This is the subject',
  content: [plain, html]
)
# attachments: is an Array of Attachment instance
params.attachments = [attachment0, attachment1]
# template_id: is a template id
params.template_id = '8481d009-d1a6-4e1b-adae-22d2426da9fe'
# sections: is a Hash
params.sections = { 'sectionkey' => 'sectionvalue' }
# headers: is a Hash
params.headers = { 'X-GLOBAL' => 'GLOBAL_VALUE' }
# categories: is an Array of String
params.categories = %w(CAT1 CAT2)
# custom_args: is a Hash
params.custom_args = { 'CUSTOM1' => 'CUSTOM_VALUE1' }
# send_at: is a Time
params.send_at = Time.new(2015, 12, 12, 12, 34, 56)
# if asm: is single Integer, it indicates group_id
params.asm = 3581
# if asm: is Array, the first Integer indicates group_id
# second Array indicates groups_to_display
params.asm = 3581, [1234, 2345]
# mail_settings: is a MailSettings instance
params.mail_settings = mail_settings
# tracking_settings: is a TrackingSettings instance
params.tracking_settings = tracking
```

### Send
```Ruby
client.send(params: params)
```

### Send a simple mail
```Ruby
to = SendGrid4r::Factory::MailFactory.create_address(
  email: 'to@example.com'
)
per = SendGrid4r::Factory::MailFactory.create_personalization(
  to: [to]
)
from = SendGrid4r::Factory::MailFactory.create_address(
  email: 'from@example.com'
)
plain = SendGrid4r::Factory::MailFactory.create_content(
  type: 'text/plain',
  value: 'Hello! TEXT'
)
params = SendGrid4r::Factory::MailFactory.create_params(
  personalizations: [per], from: from, subject: 'This is the subject',
  content: [plain]
)
client.send(params: params)
```
