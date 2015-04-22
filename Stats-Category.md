# [Category Stats](https://sendgrid.com/docs/API_Reference/Web_API_v3/Stats/categories.html)
## #get_category_stats
Category Stats provide all of your user’s email statistics for your categories.
```Ruby
stats = client.get_category_stats(
  start_date: "2015-01-01",
  categories: "cat"
)
stats = client.get_category_stats(
  start_date: "2015-01-01",
  end_date:   "2015-01-02",
  aggregated_by: SendGrid4r::REST::Stats::AggregatedBy::WEEK,
  categories: "cat"
)
stats.each do |stat|
  puts stat.date      # => "2015-01-01"
  stat.stats.each do |stat|
    metrics = stat.metrics
    puts metrics.blocks             # => 1
    puts metrics.bounce_drops       # => 1
    puts metrics.bounces            # => 1
    puts metrics.clicks             # => 1
    puts metrics.deferred           # => 1
    puts metrics.delivered          # => 1
    puts metrics.invalid_emails     # => 1
    puts metrics.opens              # => 1
    puts metrics.processed          # => 1
    puts metrics.requests           # => 1
    puts metrics.spam_report_drops  # => 1
    puts metrics.spam_reports       # => 1
    puts metrics.unique_clicks      # => 1
    puts metrics.unique_opens       # => 1
    puts metrics.unsubscribe_drops  # => 1
    puts metrics.unsubscribes       # => 1
  end
  puts stat.name      # => "cat1"
  puts stat.type      # => "category"
end
```
