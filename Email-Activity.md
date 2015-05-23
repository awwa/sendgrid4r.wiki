# [Email Activity](https://sendgrid.com/docs/API_Reference/Web_API_v3/event_activity.html)
## #get_email_activities
Retrieve a list of your recent email events.
```Ruby
events = []
events.push(SendGrid4r::Client::Event::DROPS)
events.push(SendGrid4r::Client::Event::DELIVERED)
events.push(SendGrid4r::Client::Event::BOUNCES)
events.push(SendGrid4r::Client::Event::CLICKS)
events.push(SendGrid4r::Client::Event::DEFERRED)
events.push(SendGrid4r::Client::Event::DELIVERED)
events.push(SendGrid4r::Client::Event::DROPS)
events.push(SendGrid4r::Client::Event::GROUP_UNSUBSCRIBE)
events.push(SendGrid4r::Client::Event::GROUP_RESUBSCRIBE)
events.push(SendGrid4r::Client::Event::OPENS)
events.push(SendGrid4r::Client::Event::PROCESSED)
events.push(SendGrid4r::Client::Event::PARSEAPI)
events.push(SendGrid4r::Client::Event::SPAM_REPORTS)
events.push(SendGrid4r::Client::Event::UNSUBSCRIBE)
start_time = Time.local(2015, 5, 20, 12, 23, 45)
end_time = Time.local(2015, 5, 23, 12, 23, 45)

activities = client.get_email_activities
activities = client.get_email_activities(
  email: 'test@test.com',
  events: events,
  exclude_events: events,
  start_time: start_time,
  end_time: end_time
)
activities.each do |activity|
  puts activity.email       # => 'test@example.com'
  puts activity.event       # => 'processed'
  puts activity.created     # => Time.at(1431624000)
  puts activity.category    ).to be_a(Array)
  activity.category.each do |category|
    puts category           # => 'my_category'
  end
  activity.smtp_id          # => 'filter001-2348927389'
  activity.asm_group_id     # => nil
  activity.msg_id           # => 'xxx-abc-123'
  activity.ip               # => nil
  activity.url              # => nil
end
```
With block call:
```Ruby
client.get_email_activities do |resp, req, res|
  resp =
    SendGrid4r::REST::EmailActivity.create_activities(JSON.parse(resp))
  resp.each |activity|
    puts activity  # => SendGrid4r::REST::EmailActivity::Activity
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
