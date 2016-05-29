# [Sender Identities](https://sendgrid.com/docs/API_Reference/Web_API_v3/Marketing_Campaigns/sender_identities.html)
## #post_sender
Create a Sender Identity
```Ruby
campaign_factory = SendGrid4r::Factory::CampaignFactory.new
from = campaign_factory.create_address(
  email: 'from@example.com', name: 'From Name'
)
reply_to = campaign_factory.create_address(
  email: 'replyto@example.com'
)
params = campaign_factory.create_sender(
  nickname: 'sender name', from: from, reply_to: reply_to,
  address: '123 Elm St.', address_2: 'Apt. 456',
  city: 'Denver', state: 'Colorado', zip: '80202',
  country: 'United States')
sender = client.post_sender(params: params)
puts sender.id              # => 1
puts sender.nickname        # => 'sender name'
puts sender.from.email      # => 'from@example.com'
puts sender.from.name       # => 'From Name'
puts sender.reply_to.email  # => 'replyto@example.com'
puts sender.address         # => '123 Elm St.'
puts sender.address_2       # => 'Apt. 456'
puts sender.city            # => 'Denver'
puts sender.state           # => 'Colorado'
puts sender.zip             # => '80202'
puts sender.country         # => 'United States'
puts sender.verified.status # => true/false
puts sender.verified.reason # => ''
puts sender.updated_at      # => Time
puts sender.created_at      # => Time
puts sender.locked          # => true/false
```

## #get_senders
Retrieve All Sender Identities
```Ruby
senders = client.get_senders
senders.each do |sender|
  puts sender.id              # => 1
  puts sender.nickname        # => 'sender name'
  puts sender.from.email      # => 'from@example.com'
  puts sender.from.name       # => 'From Name'
  puts sender.reply_to.email  # => 'replyto@example.com'
  puts sender.address         # => '123 Elm St.'
  puts sender.address_2       # => 'Apt. 456'
  puts sender.city            # => 'Denver'
  puts sender.state           # => 'Colorado'
  puts sender.zip             # => '80202'
  puts sender.country         # => 'United States'
  puts sender.verified.status # => true/false
  puts sender.verified.reason # => ''
  puts sender.updated_at      # => Time
  puts sender.created_at      # => Time
  puts sender.locked          # => true/false
end
```

## #patch_sender
Update a Sender Identity
```Ruby
from = campaign_factory.create_address(
  email: 'from@example.com', name: 'From Name'
)
reply_to = campaign_factory.create_address(
  email: 'replyto@example.com'
)
params = campaign_factory.create_sender(
  nickname: 'sender name', from: from, reply_to: reply_to,
  address: '123 Elm St.', address_2: 'Apt. 456',
  city: 'Denver', state: 'Colorado', zip: '80202',
  country: 'United States')
sender = client.patch_sender(
  sender_id: 1, params: params
)
puts sender.id              # => 1
puts sender.nickname        # => 'sender name'
puts sender.from.email      # => 'from@example.com'
puts sender.from.name       # => 'From Name'
puts sender.reply_to.email  # => 'replyto@example.com'
puts sender.address         # => '123 Elm St.'
puts sender.address_2       # => 'Apt. 456'
puts sender.city            # => 'Denver'
puts sender.state           # => 'Colorado'
puts sender.zip             # => '80202'
puts sender.country         # => 'United States'
puts sender.verified.status # => true/false
puts sender.verified.reason # => ''
puts sender.updated_at      # => Time
puts sender.created_at      # => Time
puts sender.locked          # => true/false
```

## #delete_sender
Delete a Sender Identity
```Ruby
client.delete_sender(sender_id: 1)
```

## #resend_sender_verification
Resend Sender Identity Verification
```Ruby
client.resend_sender_verification(sender_id: 1)
```

## #get_sender
Retrieve a Specific Sender Identity
```Ruby
sender = client.get_sender(sender_id: 1)
puts sender.id              # => 1
puts sender.nickname        # => 'sender name'
puts sender.from.email      # => 'from@example.com'
puts sender.from.name       # => 'From Name'
puts sender.reply_to.email  # => 'replyto@example.com'
puts sender.address         # => '123 Elm St.'
puts sender.address_2       # => 'Apt. 456'
puts sender.city            # => 'Denver'
puts sender.state           # => 'Colorado'
puts sender.zip             # => '80202'
puts sender.country         # => 'United States'
puts sender.verified.status # => true/false
puts sender.verified.reason # => ''
puts sender.updated_at      # => Time
puts sender.created_at      # => Time
puts sender.locked          # => true/false
```
