


### Users
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| username  | string  |  not null/unique/indexed |
| password  |  string | not null  |
| password_digest | string  | not null  |
| session_token  | string  | not null/indexed  |

### Bookings
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| user_id  | integer  |  not null/foreign key |
| spot_id  |  integer | not null/foreign key  |

### Spots
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| name  | string  |  not null |
| type  |  string | not null  |
| host_id  |  integer | not null/foreign key  |

### Reviews
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| user_id  | integer  |  not null/foreign key |
| spot_id  |  integer | not null/foreign key  |
| parent_review_id  |  integer | foreign key  |
