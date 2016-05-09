# [Campaigns](https://sendgrid.com/docs/User_Guide/Marketing_Campaigns/api_campaigns.html)
## #post_campaign
Create a Campaign with suppression_group_id
```Ruby
campaign_factory = SendGrid4r::Factory::CampaignFactory.new
params = campaign_factory.create(
  title: 'title', subject: 'subject', sender_id: 493,
  list_ids: [345], categories: ['cat1'],
  suppression_group_id: 123, ip_pool: 'marketing', html_content: 'html',
  plain_content: 'plain')
campaign = client.post_campaign(params: params)
puts campaign.id                    # => 986724
puts campaign.title                 # => 'title'
puts campaign.subject               # => 'subject'
puts campaign.sender_id             # => 493
puts campaign.list_ids              # => [345]
puts campaign.segment_ids           # => [110]
puts campaign.categories            # => ['cat1']
puts campaign.suppression_group_id  # => 123
puts campaign.ip_pool               # => 'marketing'
puts campaign.html_content          # => 'html'
puts campaign.plain_content         # => 'plain'
```

Create a Campaign with custom_unsubscribe_url
```Ruby
campaign_factory = SendGrid4r::Factory::CampaignFactory.new
params = campaign_factory.create(
  title: 'title', subject: 'subject', sender_id: 493,
  list_ids: [345], categories: ['cat1'],
  custom_unsubscribe_url: 'https://custom.unsubscribe.url',
  ip_pool: 'marketing', html_content: 'html', plain_content: 'plain')
campaign = client.post_campaign(params: params)
puts campaign.id                    # => 986724
puts campaign.title                 # => 'title'
puts campaign.subject               # => 'subject'
puts campaign.sender_id             # => 493
puts campaign.list_ids              # => [345]
puts campaign.segment_ids           # => [110]
puts campaign.categories            # => ['cat1']
puts campaign.custom_unsubscribe_url# => 'https://custom.unsubscribe.url'
puts campaign.ip_pool               # => 'marketing'
puts campaign.html_content          # => 'html'
puts campaign.plain_content         # => 'plain'
```

## #get_campaigns
Get all Campaigns
```Ruby
campaigns = client.get_campaigns
campaigns.result.each do |campaign|
  puts campaign.id                    # => 986724
  puts campaign.title                 # => 'title'
  puts campaign.subject               # => 'subject'
  puts campaign.sender_id             # => 493
  puts campaign.list_ids              # => [345]
  puts campaign.segment_ids           # => [110]
  puts campaign.categories            # => ['cat1']
  puts campaign.suppression_group_id  # => 123
  puts campaign.custom_unsubscribe_url# => 'https://custom.unsubscribe.url'
  puts campaign.ip_pool               # => 'marketing'
  puts campaign.html_content          # => 'html'
  puts campaign.plain_content         # => 'plain'
end
```

## #get_campaign
View a Campaign
```Ruby
campaign = client.get_campaign(campaign_id: 986724)
puts campaign.id                    # => 986724
puts campaign.title                 # => 'title'
puts campaign.subject               # => 'subject'
puts campaign.sender_id             # => 493
puts campaign.list_ids              # => [345]
puts campaign.segment_ids           # => [110]
puts campaign.categories            # => ['cat1']
puts campaign.suppression_group_id  # => 123
puts campaign.custom_unsubscribe_url# => 'https://custom.unsubscribe.url'
puts campaign.ip_pool               # => 'marketing'
puts campaign.html_content          # => 'html'
puts campaign.plain_content         # => 'plain'
```

## #delete_campaign
Delete a Campaign
```Ruby
client.delete_campaign(campaign_id: 986724)
```

## #patch_campaign
Update a Campaign
```Ruby
campaign = client.get_campaign(campaign_id: 986724)
campaign.title = 'edit title'
campaign = client.patch_campaign(
  campaign_id: campaign.id, params: campaign
)
puts campaign.id                    # => 986724
puts campaign.title                 # => 'edit title'
puts campaign.subject               # => 'subject'
puts campaign.sender_id             # => 493
puts campaign.list_ids              # => [345]
puts campaign.segment_ids           # => [110]
puts campaign.categories            # => ['cat1']
puts campaign.suppression_group_id  # => 123
puts campaign.custom_unsubscribe_url# => 'https://custom.unsubscribe.url'
puts campaign.ip_pool               # => 'marketing'
puts campaign.html_content          # => 'html'
puts campaign.plain_content         # => 'plain'
```

## #send_campaign
Send a Campaign
```Ruby
result = client.send_campaign(campaign_id: 986724)
puts result.id      # => 123
puts result.status  # => 'Scheduled'
```

## #schedule_campaign
Schedule a Campaign
```Ruby
result = client.schedule_campaign(
  campaign_id: 986724,
  send_at: Time.new(2015, 12, 12, 12, 34, 56)
)
puts result.id      # => 986724
puts retult.status  # => 'Scheduled'
puts result.send_at # => Time.new(2015, 12, 12, 12, 34, 56)
```

## #resuchedule_campaign
Update a Scheduled Campaign
```Ruby
result = client.reschedule_campaign(
  campaign_id: 986724,
  send_at: Time.new(2015, 11, 11, 11, 11, 11)
)
puts result.id      # => 986724
puts retult.status  # => 'Scheduled'
puts result.send_at # => Time.new(2015, 11, 11, 11, 11, 11)
```

## #get_schedule_time_campaign
View Scheduled Time of a Campaign
```Ruby
result = client.get_schedule_time_campaign(
  campaign_id: 986724
)
puts result.send_at # => Time.new(2015, 11, 11, 11, 11, 11)
```

## #unschedule_campaign
Unschedule a Scheduled Campaign
```Ruby
client.unschedule_campaign(campaign_id: 986724)
```

## #test_campaign
Send a Test Campaign
```Ruby
client.test_campaign(campaign_id: 986724, to: 'test@example.com')
```
