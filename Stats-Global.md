# [Global Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/global.html)
## #get_global_stats
Global Stats provide all of your user’s email statistics for a given date range.
```Ruby
top_stats = client.get_global_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_global_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK  # |DAY|WEEK|MONTH|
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
  end
end
```
With block call:
```Ruby
client.get_global_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-01',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK # |DAY|WEEK|MONTH|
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
