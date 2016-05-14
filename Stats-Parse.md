# [Parse Webhook Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/parse.html)

SendGrid4r::REST::Stats::AggregatedBy::DAY, WEEK and MONTH is deprecated for aggregated_by parameter.

## #get_parse_stats
Gets statistics for Parse Webhook usage.
```Ruby
top_stats = client.get_parse_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_parse_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: :week  # |:day|:week|:month|
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat.metrics.received           # => 1
  end
end
```
