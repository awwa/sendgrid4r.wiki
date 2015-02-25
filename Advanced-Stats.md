# [Advanced Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/advanced.html)
## GET
Gets email statistics by country and state/province.
```Ruby
stats = client.get_geo_stats(
  start_date: "2015-01-01"
)
stat = client.get_geo_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK,
  country: "US"     # "US"|"CA"
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.clicks             # => 1
    puts metrics.opens              # => 1
    puts metrics.unique_clicks      # => 1
    puts metrics.unique_opens       # => 1
  end
  puts stat.name      # => "US"
  puts stat.type      # => "country"
end
```

## GET
Gets email statistics by device type.
```Ruby
stats = client.get_devices_stats(
  start_date: "2015-01-01"
)
stat = client.get_devices_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.opens              # => 1
    puts metrics.unique_opens       # => 1
  end
  puts stat.name      # => "Webmail"
  puts stat.type      # => "device"
end
```

## GET
Gets email statistics by client type.
```Ruby
stats = client.get_clients_stats(
  start_date: "2015-01-01"
)
stat = client.get_clients_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.opens              # => 1
    puts metrics.unique_opens       # => 1
  end
  puts stat.name      # => "Gmail"
  puts stat.type      # => "client"
end
```

## GET
Gets email statistics for a single client type.
```Ruby
stats = client.get_clients_type_stats(
  start_date: "2015-01-01",
  client_type: "phone"  # "phpne"|"tablet"|"webmail"|"desktop"
)
stat = client.get_clients_type_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK,
  client_type: "phone"  # "phpne"|"tablet"|"webmail"|"desktop"
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.opens              # => 1
    puts metrics.unique_opens       # => 1
  end
  puts stat.name      # => "Gmail"
  puts stat.type      # => "client"
end
```

## GET
Gets email statistics by email service provider (ESP).
```Ruby
stats = client.get_esp_stats(
  start_date: "2015-01-01"
)
stats = client.get_esp_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK,
  esps: "sss"
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.blocks             # => 1
    puts metrics.bounces            # => 1
    puts metrics.clicks             # => 1
    puts metrics.deferred           # => 1
    puts metrics.delivered          # => 1
    puts metrics.drops              # => 1
    puts metrics.opens              # => 1
    puts metrics.spam_reports       # => 1
    puts metrics.unique_clicks      # => 1
    puts metrics.unique_opens       # => 1
  end
  puts stat.name      # => "Gmail"
  puts stat.type      # => "esp"
end
```

## GET
Gets email statistics by browser.
```Ruby
stats = client.get_browsers_stats(
  start_date: "2015-01-01"
)
stats = client.get_browsers_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK,
  browsers: "Chrome"
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.clicks             # => 1
    puts metrics.unique_clicks      # => 1
  end
  puts stat.name      # => "Firefox"
  puts stat.type      # => "browser"
end
```

## GET
Gets statistics for Parse Webhook usage.
```Ruby
stats = client.get_parse_stats(
  start_date: "2015-01-01"
)
stats = client.get_parse_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.received           # => 1
  end
end
```
