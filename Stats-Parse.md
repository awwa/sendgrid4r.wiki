# [Parse Webhook Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/parse.html)
## #get_parse_stats
Gets statistics for Parse Webhook usage.
```Ruby
top_stats = client.get_parse_stats(
  start_date: '2015-01-01'
)
top_stats = client.get_parse_stats(
  start_date: '2015-01-01',
  end_date:   '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK
)
puts top_stats          # => Array
top_stats.each do |top_stat|
  puts top_stat         # => SendGrid4r::REST::Stats::TopStat
  puts top_stat.date    # => '2015-01-01'
  top_stat.stats.each do |stat|
    puts stat           # => SendGrid4r::REST::Stats::Stat
    puts stat.metrics   # => SendGrid4r::REST::Stats::Metric
    puts stat.metrics.received           # => 1
  end
end
```
With block call:
```Ruby
client.get_parse_stats(
  start_date: '2015-01-01',
  end_date: '2015-01-02',
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK
) do |resp, req, res|
  resp =
    SendGrid4r::REST::Stats.create_top_stats(
      JSON.parse(resp)
    )
  expect(resp).to be_a(Array)
  resp.each do |stat|
    expect(stat).to be_a(SendGrid4r::REST::Stats::TopStat)
  end
  expect(req).to be_a(RestClient::Request)
  expect(res).to be_a(Net::HTTPOK)
end
```
