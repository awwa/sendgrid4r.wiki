# [Categories](https://sendgrid.com/docs/API_Reference/Web_API_v3/Categories/categories.html)
## #get_categories
Retrieve a list of your categories.
```Ruby
categories = client.get_categories
categories.each do |cat|
  puts cat.category     # => 'cat1'
end
```
```Ruby
categories = client.get_categories(category: 'abc', limit: 100, offset: 200)
categories.each do |cat|
  puts cat.category     # => 'cat1'
end
```
