# [Advanced Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/advanced.html)
## #get_geo_stats
Gets email statistics by country and state/province.
```Ruby
top_stats = client.get_geo_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_geo_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  country: 'US'         # 'US'|'CA'
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
    puts stat.metrics.clicks        # => 1
    puts stat.metrics.opens         # => 1
    puts stat.metrics.unique_clicks # => 1
    puts stat.metrics.unique_opens  # => 1
    puts stat.name      # => 'US'
    puts stat.type      # => 'country'
  end
end
```
With block call:
```Ruby
client.get_geo_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  country: 'US'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Stats.create_top_stats(
      JSON.parse(resp)
    )
  puts resp             # => Array
  resp.each do |top_stat|
    puts top_stat       # => SendGrid4r::REST::Stats::TopStat
    puts top_stat.date  # => '2015-01-01'
    top_stat.stats.each do |stat|
      puts stat         # => SendGrid4r::REST::Stats::Stat
      puts stat.metrics # => SendGrid4r::REST::Stats::Metric
    end
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_devices_stats
Gets email statistics by device type.
```Ruby
top_stats = client.get_devices_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_devices_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK # |DAY|WEEK|MONTH|
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
    puts stat.metrics.opens              # => 1
    puts stat.metrics.unique_opens       # => 1
    puts stat.name      # => 'Webmail'
    puts stat.type      # => 'device'
  end
end
```
With block call:
```Ruby
client.get_devices_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK # |DAY|WEEK|MONTH|
) do |resp, req, res|
resp =
  SendGrid4r::REST::Stats.create_top_stats(
    JSON.parse(resp)
  )
  puts resp             # => Array
  resp.each do |top_stat|
    puts top_stat       # => SendGrid4r::REST::Stats::TopStat
    puts top_stat.date  # => '2015-01-01'
    top_stat.stats.each do |stat|
      puts stat         # => SendGrid4r::REST::Stats::Stat
      puts stat.metrics # => SendGrid4r::REST::Stats::Metric
    end
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_clients_stats
Gets email statistics by client type.
```Ruby
stats = client.get_clients_stats(
  start_date: '2015-01-01'
)
stat = client.get_clients_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK # |DAY|WEEK|MONTH|
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
    puts stat.metrics.opens              # => 1
    puts stat.metrics.unique_opens       # => 1
    puts stat.name      # => 'Gmail'
    puts stat.type      # => 'client'
  end
end
```
With block call:
```Ruby
client.get_clients_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK # |DAY|WEEK|MONTH|
) do |resp, req, res|
  SendGrid4r::REST::Stats.create_top_stats(
    JSON.parse(resp)
  )
  puts resp             # => Array
  resp.each do |top_stat|
    puts top_stat       # => SendGrid4r::REST::Stats::TopStat
    puts top_stat.date  # => '2015-01-01'
    top_stat.stats.each do |stat|
      puts stat         # => SendGrid4r::REST::Stats::Stat
      puts stat.metrics # => SendGrid4r::REST::Stats::Metric
    end
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_clients_type_stats
Gets email statistics for a single client type.
```Ruby
top_stats = client.get_clients_type_stats(
  start_date: '2015-01-01',
  client_type: 'phone'  # 'phpne'|'tablet'|'webmail'|'desktop'
)
top_stats = client.get_clients_type_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  client_type: 'phone'  # 'phpne'|'tablet'|'webmail'|'desktop'
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
    puts stat.metrics.opens              # => 1
    puts stat.metrics.unique_opens       # => 1
    puts stat.name      # => 'Gmail'
    puts stat.type      # => 'client'
  end
end
```
With block call:
```Ruby
client.get_clients_type_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  client_type: 'webmail'
) do |resp, req, res|
  SendGrid4r::REST::Stats.create_top_stats(
    JSON.parse(resp)
  )
  puts resp             # => Array
  resp.each do |top_stat|
    puts top_stat       # => SendGrid4r::REST::Stats::TopStat
    puts top_stat.date  # => '2015-01-01'
    top_stat.stats.each do |stat|
      puts stat         # => SendGrid4r::REST::Stats::Stat
      puts stat.metrics # => SendGrid4r::REST::Stats::Metric
    end
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_mailbox_provider_stats
Gets email statistics by mailbox provider.
```Ruby
top_stats = client.get_mailbox_provider_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_mailbox_provider_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  esps: 'sss'
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
    puts stat.metrics.blocks             # => 1
    puts stat.metrics.bounces            # => 1
    puts stat.metrics.clicks             # => 1
    puts stat.metrics.deferred           # => 1
    puts stat.metrics.delivered          # => 1
    puts stat.metrics.drops              # => 1
    puts stat.metrics.opens              # => 1
    puts stat.metrics.spam_reports       # => 1
    puts stat.metrics.unique_clicks      # => 1
    puts stat.metrics.unique_opens       # => 1
    puts stat.name      # => 'Gmail'
    puts stat.type      # => 'mailbox_provider'
  end
end
```
With block call:
```Ruby
client.get_mailbox_providers_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  esps: 'sss'
) do |resp, req, res|
SendGrid4r::REST::Stats.create_top_stats(
  JSON.parse(resp)
)
  puts resp             # => Array
  resp.each do |top_stat|
    puts top_stat       # => SendGrid4r::REST::Stats::TopStat
    puts top_stat.date  # => '2015-01-01'
    top_stat.stats.each do |stat|
      puts stat         # => SendGrid4r::REST::Stats::Stat
      puts stat.metrics # => SendGrid4r::REST::Stats::Metric
    end
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_browsers_stats
Gets email statistics by browser.
```Ruby
top_stats = client.get_browsers_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_browsers_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  browsers: 'Chrome'
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
    puts stat.metrics.clicks             # => 1
    puts stat.metrics.unique_clicks      # => 1
    puts stat.name      # => 'Firefox'
    puts stat.type      # => 'browser'
  end
end
```
With block call:
```Ruby
client.get_browsers_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  browsers: 'chrome'
) do |resp, req, res|
  puts resp             # => Array
  resp.each do |top_stat|
    puts top_stat       # => SendGrid4r::REST::Stats::TopStat
    puts top_stat.date  # => '2015-01-01'
    top_stat.stats.each do |stat|
      puts stat         # => SendGrid4r::REST::Stats::Stat
      puts stat.metrics # => SendGrid4r::REST::Stats::Metric
    end
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
