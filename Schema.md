


### Users
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| username  | string  |  not null/unique/indexed |
| email  | string  |  not null/unique|
| fname  | string  |  not null|
| lname  | string  |  not null|
| bio  | string  | not null |
| trip_count  | integer  | not null |
| password  |  string | not null  |
| password_digest | string  | not null  |
| session_token  | string  | not null/indexed  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime | not null  |

* 'bio' and 'trip_count' are displayed in user profiles.

### Bookings
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| user_id  | integer  |  not null/foreign key |
| spot_id  |  integer | not null/foreign key  |
| start_date  |  datetime | not null  |
| end_date  |  datetime | not null  |
| num_guests  |  integer | not null  |
| total_price  |  integer | not null  |
| status  |  string | not null  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime | not null  |

* booking 'status' can be 'approved','pending approval' or 'rejected'.
* user_id is a foreign key, references 'users' table primary key.
* spot_id is a foreign key, references 'spots' table primary key.

### Spots
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| name  | string  |  not null |
| price  | integer  |  not null |
| city  | string  |  not null |
| state  | string  |  not null |
| latitude  | float  |  not null |
| longitude  | float  |  not null |
| category  |  string | not null  |
| host_id  |  integer | not null/foreign key  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime | not null  |

* host_id is a foreign key, references 'spots' table primary key.
* category can be of 5 types: ['Tent Camping','RV Park', 'Glamping', 'Beach Camping', Lake Camping']

### Reviews
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| title  | string  | not null  |
| body  | string  | not null  |
| rating  | integer  | not null  |
| user_id  | integer  |  not null/foreign key |
| spot_id  |  integer | not null/foreign key  |
| parent_review_id  |  integer | foreign key  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime | not null  |

* parent_review_id is a foreign key, references 'reviews' id, may be null for top level reviews.
* user_id is a foreign key, references 'users' table primary key.
* spot_id is a foreign key, references 'spots' table primary key.

### Amenities
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| spot_id  | integer  | not null/foreign key  |
| body  | string  | not null  |
| kitchen  | boolean  | not null  |
| showers  | boolean  | not null  |
| picnic_table  | boolean  | not null  |
| wifi  | boolean  | not null  |
| bins  | boolean  | not null  |
| laundry  | boolean  | not null  |
| potable_water  | boolean  | not null  |

* spot_id is a foreign key, references 'spots' table primary key.

### Essentials
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| spot_id  | integer  | not null/foreign key  |
| campfires_allowed  | boolean  | not null  |
| toilet  | boolean  | not null  |
| pets_allowed  | boolean  | not null  |

* spot_id is a foreign key, references 'spots' table primary key.

### Campsite
| column_name  |  data_type | index/key/presence  |  
|---|---|---|
| id  | integer  | primary key  |
| spot_id  | integer  | not null/foreign key  |
| lodging_type  | boolean  | not null  |
| number_of_guests_allowed  | integer  | not null  |
| number_of_sites  | integer  | not null  |
| parking  | boolean  | not null  |
| ada_access  | boolean  | not null  |

* spot_id is a foreign key, references 'spots' table primary key.