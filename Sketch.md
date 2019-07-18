# Features
## yes pls

- multiple users
- CRUD of subscribed feeds
- support both RSS and Atom feeds
- mark entries as read/unread
- push notifications for new entries
  - allow limiting this to specific feeds
- filter by title, content, read, unread, favorites
- bookmarking/favorite entries
- fetch and cache the actual articles incl. CSS and images for offline viewing. sync with server when available.
  - use SHA hash of cached file content as cache key for deduplication of common files
- import feed list from YouTube [Subscription manager > Export subscriptions](https://www.youtube.com/subscription_manager)
- play podcasts and videos in browser and remember last position

## dunno
- organize feeds using category tree or tags
- look into newer stuff like [WebSub](https://en.wikipedia.org/wiki/WebSub)


# Tables
Tags
  - name: char(20)
  - foreign keys: user_id
  - unique compound index on name, user_id

Feeds
  - name: char(TODO: consider RSS specification)
  - url: char(TODO: see above)
  - unique index on url

UserFeeds (-> Subscriptions?)
  - foreign keys: user_id, feed_id

UserFeedTags (-> SubscriptionTags?)
  - foreign keys: user_feed_id, tag_id

Users TODO

# Routes
content type: application/json

path prefix: /api/v1

path: /subscriptions
- GET: list subscriptions, subscriptionTags for the subscription
  - [{ id: 1, name: 'PowerfulJRE', tag_ids: [1, 2] }]
- POST: add new subscription, add new subscriptionTags, add new feed if it does not exist yet
  - { url: 'https://some.url', tag_ids: [1] }

path: /subscriptions/:id
- PATCH: update subscriptionTags for the subscription
  - { tag_ids: [1] }
- DELETE: delete the subscription and its subscriptionTags

path: /tags
TODO: can the user change & save the order of tags?
- GET: list user's tags
  - [{ id: 1, name: 'youtube' }]
- POST: add a new tag
  - { name: 'some name' }

path: /tags/:id
- PUT: replace the tag, body: see POST
- DELETE: delete the tag

