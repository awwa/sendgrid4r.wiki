# [Parse Webhook Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/parse.html)
## #get_parse_stats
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
