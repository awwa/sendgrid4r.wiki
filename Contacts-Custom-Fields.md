# [Custom Fields](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api_campaigns.html)
## #post_campaign
Create a Campaign
```Ruby
campaign_factory = SendGrid4r::Factory::CampaignFactory.new
params = campaign_factory.create(
  title: 'title', subject: 'subject', sender_id: 493,
  list_ids: [345], categories: ['cat1'],
  suppression_group_id: 123, html_content: 'html',
  plain_content: 'plain')
campaign = client.post_campaign(params: params)
puts campaign.title                # => 'title'
puts campaign.subject              # => 'subject'
puts campaign.sender_id            # => 493
puts campaign.list_ids             # => [345]
puts campaign.categories           # => ['cat1']
puts campaign.suppression_group_id # => 123
puts campaign.html_content         # => 'html'
puts campaign.plain_content        # => 'plain'
```
















## #get_custom_fields
List Custom Field.
```Ruby
fields = client.get_custom_fields
fields.each do |field|
  puts field.id   # => Fixnum
  puts field.name # => 'birthday'
  puts field.type # => 'text'/'date'/'number'
end
```

## #get_custom_field
List a Single Custom Field.
```Ruby
field = client.get_custom_field(custom_field_id: field.id)
puts field.id   # => Fixnum
puts field.name # => 'birthday'
puts field.type # => 'text'/'date'/'number'
```

## #delete_custom_field
Delete a Single Custom Field.
```Ruby
client.delete_custom_field(custom_field_id: field.id)
```
