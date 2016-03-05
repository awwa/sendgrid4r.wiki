# [Spam Reports](https://sendgrid.com/docs/API_Reference/Web_API_v3/spam_reports.html)
## #get_spam_reports
List all spam reports.
```Ruby
spam_reports = client.get_spam_reports
spam_reports.each do |spam_report|
  puts spam_report.created   # => Time
  puts spam_report.email     # => 'Test@example.com'
  puts spam_report.ip        # => '10.63.202.100'
end
```

## #delete_spam_reports
Delete spam reports
```Ruby
client.delete_spam_reports(delete_all: true)
client.delete_spam_reports(emails: ['a1@spam_report.com', 'a2@spam_report.com'])
```

## #get_spam_report
Get a spam report
```Ruby
spam_report = client.get_spam_report(email: 'a1@spam_report.com')
puts spam_report.created   # => Time
puts spam_report.email     # => 'Test@example.com'
puts spam_report.ip        # => '10.63.202.100'
```

## #delete_spam_report
Delete a spam report
```Ruby
client.delete_spam_report(email: 'a1@spam_report.com')
```
