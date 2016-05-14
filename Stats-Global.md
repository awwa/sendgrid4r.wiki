# [Global Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/global.html)

SendGrid4r::REST::Stats::AggregatedBy::DAY, WEEK and MONTH is deprecated for aggregated_by parameter.

## #get_global_stats
Global Stats provide all of your user’s email statistics for a given date range.
```Ruby
top_stats = client.get_global_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_global_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: :week # |:day|:week|:month|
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
  end
end
```
