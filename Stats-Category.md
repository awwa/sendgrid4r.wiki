# [Category Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/categories.html)
## #get_category_stats
Category Stats provide all of your user’s email statistics for your categories.
```Ruby
top_stats = client.get_category_stats(
  start_date: '2015-01-01',
  categories: 'cat'
)
top_stats = client.get_category_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  categories: 'cat'
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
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
    puts stat.name      # => 'cat1'
    puts stat.type      # => 'category'
  end
end
```
With block call:
```Ruby
client.get_categories_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK, # |DAY|WEEK|MONTH|
  categories: 'yui'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Stats.create_top_stats(
      JSON.parse(resp)
    )
  puts resp   # => Array
  resp.stats.each do |stat|
    puts stat # => SendGrid4r::REST::Stats::TopStat
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_categories_stats_sums
Gets the total sums of each email statistic metric for all categories over the given date range.
```Ruby
top_stat = client.get_categories_stats_sums(start_date: '2015-01-01')
top_stat = client.get_categories_stats_sums(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  sort_by_metric: 'opens',
  sort_by_direction: 'desc',
  limit: 5,
  offset: 0
)
puts top_stat.date    # => '2015-01-01'
top_stat.stats.each do |stat|
  puts stat           # => SendGrid4r::REST::Stats::Stat
  puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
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
  puts stat.name      # => 'cat1'
  puts stat.type      # => 'category'
end
```
With block call:
```Ruby
client.get_categories_stats_sums(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  sort_by_metric: 'opens',
  sort_by_direction: 'desc',
  limit: 5,
  offset: 0
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Stats.create_top_stat(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Stats::TopStat
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
