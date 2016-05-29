# [Subuser Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/subusers.html)

SendGrid4r::REST::Stats::AggregatedBy::DAY, WEEK and MONTH is deprecated for aggregated_by parameter.

## #get_subuser_stats
Subuser Stats provide all of your user’s email statistics for your subuser accounts.
```Ruby
top_stats = client.get_subuser_stats(
  start_date: '2015-01-01',
  subusers: 'subusername'
)
top_stats = client.get_subuser_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: :week, # |:day|:week|:month|
  subusers: 'subusername'
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat.metrics.blocks             # => 1
    puts stat.metrics.bounce_drops       # => 1
    puts stat.metrics.bounces            # => 1
    puts stat.metrics.clicks             # => 1
    puts stat.metrics.deferred           # => 1
    puts stat.metrics.delivered          # => 1
    puts stat.metrics.invalid_emails     # => 1
    puts stat.metrics.opens              # => 1
    puts stat.metrics.processed          # => 1
    puts stat.metrics.requests           # => 1
    puts stat.metrics.spam_report_drops  # => 1
    puts stat.metrics.spam_reports       # => 1
    puts stat.metrics.unique_clicks      # => 1
    puts stat.metrics.unique_opens       # => 1
    puts stat.metrics.unsubscribe_drops  # => 1
    puts stat.metrics.unsubscribes       # => 1
    puts stat.name      # => 'user1'
    puts stat.type      # => 'subuser'
  end
end
```

## #get_subuser_stats_sums
Gets the total sums of each email statistic metric for all subusers over the given date range.
```Ruby
top_stat = client.get_subuser_stats_sums(
  start_date: '2015-01-01'
)
top_stat = client.get_subuser_stats_sums(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  sort_by_metric: :opens,
  sort_by_direction: :desc,  # :desc|:asc
  limit:      50,
  offset:     0
)
puts top_stat.date    # => '2015-01-01'
top_stat.stats.each do |stat|
  puts stat.metrics.blocks             # => 1
  puts stat.metrics.bounce_drops       # => 1
  puts stat.metrics.bounces            # => 1
  puts stat.metrics.clicks             # => 1
  puts stat.metrics.deferred           # => 1
  puts stat.metrics.delivered          # => 1
  puts stat.metrics.invalid_emails     # => 1
  puts stat.metrics.opens              # => 1
  puts stat.metrics.processed          # => 1
  puts stat.metrics.requests           # => 1
  puts stat.metrics.spam_report_drops  # => 1
  puts stat.metrics.spam_reports       # => 1
  puts stat.metrics.unique_clicks      # => 1
  puts stat.metrics.unique_opens       # => 1
  puts stat.metrics.unsubscribe_drops  # => 1
  puts stat.metrics.unsubscribes       # => 1
  puts stat.name      # => 'user1'
  puts stat.type      # => 'subuser'
end
```

## #get_subusers_stats_montyly
Retrieve the monthly email statistics for all subusers over the given date range.
```Ruby
top_stat = client.get_subusers_stats_monthly(
  date:     '2015-01-01',
  subuser:  'subuser',
  sort_by_metric: :opens,
  sort_by_direction: :desc, # :desc|:asc
  limit:    5,
  offset:   0
)
puts top_stat.date    # => '2015-01-01'
top_stat.stats.each do |stat|
  puts stat.metrics.blocks             # => 1
  puts stat.metrics.bounce_drops       # => 1
  puts stat.metrics.bounces            # => 1
  puts stat.metrics.clicks             # => 1
  puts stat.metrics.deferred           # => 1
  puts stat.metrics.delivered          # => 1
  puts stat.metrics.invalid_emails     # => 1
  puts stat.metrics.opens              # => 1
  puts stat.metrics.processed          # => 1
  puts stat.metrics.requests           # => 1
  puts stat.metrics.spam_report_drops  # => 1
  puts stat.metrics.spam_reports       # => 1
  puts stat.metrics.unique_clicks      # => 1
  puts stat.metrics.unique_opens       # => 1
  puts stat.metrics.unsubscribe_drops  # => 1
  puts stat.metrics.unsubscribes       # => 1
  puts stat.name      # => 'user1'
  puts stat.type      # => 'subuser'
end
```

## #get_subuser_stats_monthly
Retrieve the monthly email statistics for a single subuser.
```Ruby
top_stat = client.get_subuser_stats_monthly(
  subuser_name: 'subuser',
  date: '2015-01-01',
  sort_by_metric: :opens,
  sort_by_direction: :desc, # :desc|:asc
  limit: 5,
  offset: 0
)
puts top_stat.date    # => '2015-01-01'
top_stat.stats.each do |stat|
  puts stat.metrics.blocks             # => 1
  puts stat.metrics.bounce_drops       # => 1
  puts stat.metrics.bounces            # => 1
  puts stat.metrics.clicks             # => 1
  puts stat.metrics.deferred           # => 1
  puts stat.metrics.delivered          # => 1
  puts stat.metrics.invalid_emails     # => 1
  puts stat.metrics.opens              # => 1
  puts stat.metrics.processed          # => 1
  puts stat.metrics.requests           # => 1
  puts stat.metrics.spam_report_drops  # => 1
  puts stat.metrics.spam_reports       # => 1
  puts stat.metrics.unique_clicks      # => 1
  puts stat.metrics.unique_opens       # => 1
  puts stat.metrics.unsubscribe_drops  # => 1
  puts stat.metrics.unsubscribes       # => 1
  puts stat.name      # => 'user1'
  puts stat.type      # => 'subuser'
end
```
