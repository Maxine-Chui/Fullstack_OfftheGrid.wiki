## Users
| column name   | data type   | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| username      | string      |   not null, indexed, unique |
| email | string      |    not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| img_url | string | |
| created at | datetime | not null |
| updated at | datetime | not null |

## Posts
| column name   | data type   | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| img_url | string | not null |
| author_id | integer | not null, indexed, foreign key | 
| caption | string | |
| created at | datetime | not null |
| updated at | datetime | not null |

## Comments
| column name   | data type   | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| body | string | not null | 
| post_id | integer | not null, indexed, foreign key |
| author_id | integer | not null, indexed, foreign key |
| created at | datetime | not null |
| updated at | datetime | not null |

## Likes
| column name   | data type   | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| post_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |
| created at | datetime | not null |
| updated at | datetime | not null |

## Follows
| column name   | data type   | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| follower_id | integer | not null, indexed, foreign key |
| created at | datetime | not null |
| updated at | datetime | not null |

## Location
| column name   | data type   | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| location | string | not null, indexed |
| post_id | integer | not null, indexed, foreign key | 

## Hashtags
| column name   | data type   | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| tag | string | not null, indexed |
| post_id | integer | not null, indexed, foreign key |
| created at | datetime | not null |
| updated at | datetime | not null |