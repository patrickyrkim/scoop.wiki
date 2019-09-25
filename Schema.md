`users`
---
| Column Name  | Data Type | Detail |
| --- | --- | --- |
| id  | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null |
| created_at | datetime | not null |
| password_digest | string | not null |
| session_token | string | not null, unique |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `users` has_many `reviews`

***

`businesses`
---
| Column Name  | Data Type | Detail |
| --- | --- | --- |
| id  | integer  | not null, primary key |
| name | string  | not null |
| address | string  | not null |
| city | string  | not null |
| state | string  | not null |
| integer | string  | not null |
| website | string | not null |
| description  | string  | not null |
| phone_number | string | not null |
| price_range | string | not null |
| credit_card | string | not null |
| parking | string | not null |
| wifi | string | not null |
| restroom | string | not null |
| category | string | not null |
| open_time | string | not null |
| close_time | string | not null |
| rating | integer  | not null |
| lat | string  | not null |
| lng | string  | not null |

* `businesses` has_many `reviews`

***

`reviews`
---
| Column Name  | Data Type | Detail |
| --- | --- | --- |
| id  | integer  | not null, primary key |
| author_id | integer  | not null, foreign key |
| business_id | integer  | not null, foreign key |
| rating | integer  | not null |
| body | string | not null |
| created_at | datetime | not null |

* `author_id` references `user`
* `business_id` references `business`
* index on `author_id`
* `reviews` belongs_to `users`
* `reviews` belongs_to `businesses`

***
**BONUS**
---
`review_ratings`
---
| Column Name  | Data Type | Detail |
| --- | --- | --- |
| id  | integer  | not null, primary key |
| user_id | integer  | not null, foreign key |
| review_id | integer  | not null, foreign key |
| rating | string | not null |

* `user_id` references `users`
* `review_id` references `reviews`
* `review_ratings` belongs_to a `review` and a `user`