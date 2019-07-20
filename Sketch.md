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
  - name
  - foreign keys: user_id
  - unique compound index on name, user_id

Feeds
  - title
  - link
  - description? TODO needs UI
  - icon? TODO needs UI
  - unique index on link

Subscriptions
  - foreign keys: user_id, feed_id

SubscriptionTags
  - foreign keys: subscription_id, tag_id

Items
  - title
  - link
  - published_date
  - description? TODO needs UI
  - foreign keys: feed_id

ReadItems
  - foreign keys: user_id, item_id

BookmarkedItems
  - foreign keys: user_id, item_id

Users
  - email

# Routes
content type: application/json

path prefix: /api/v1

path: /subscriptions
- GET: list subscriptions, subscriptionTags for the subscription
  - [{ id: 1, title: 'PowerfulJRE', tag_ids: [1, 2] }]
- POST: add new subscription, add new subscriptionTags, add new feed if it does not exist yet
  - { link: 'https://some.url', tag_ids: [1] }

path: /subscriptions/:id
- PATCH: update subscriptionTags for the subscription
  - { tag_ids: [1] }
- DELETE: delete the subscription and its subscriptionTags

path: /tags
TODO: can the user change & save the order of tags?
- GET: list user's tags
  - [{ id: 1, name: 'youtube' }]
- POST: add a new tag
  - { name: 'tech news' }

path: /tags/:id
- PUT: replace the tag, body: see POST
- DELETE: delete the tag

path: /items
- GET: list items of subscribed feeds
  - [{ id: 1, title: 'The Battery Inside Out', link: 'https://some.url', published_date: '2019-07-20T19:30:45+09:00', subscription_id: 123 }, ...]
  - ?status
    - optional query parameter
    - filter by ReadItems or BookmarkedItems
      - e.g. 'unread' or 'bookmarked'
  - ?subscription_ids
    - optional query parameter
    - filter by subscription_ids
      - e.g. [123, 124]

TODO: API for read / bookmarked item status