### `users`

| **column name** |**data type**|    **details**          |
|:---------------:|:---------:|:-------------------------:|
|      `id`       |   integer |   not null, primary key   |
|   `username`    |   string  | not null, indexed, unique |
|     `email`     |   string  |          not null         |
|`password_digest`|   string  | not null, indexed, unique |
| `session_token` |   string  | nut null, indexed, unique |
|    `balance`    |   integer |          not null         |
|`portfolio_value`|   integer |          not null         |
|   `created_at`  |  datetime |          not null         |
|   `updated_at`  |  datetime |          not null         |

index on `username`, `unique: true`
<br/>
index on `email`, `unique: true` 
<br/>
index on `session_token`, `unique: true`
<br/>

### `portfolio`

### `companies`
| **column name** | **data type** |    **details**    |
|:-----------:|:---------:|:-------------------------:|
|    `id`     |   integer |   not null, primary key   |
|   `name`    |   string  | not null, indexed, unique |
|  `ticker`   |   string  | not null, indexed, unique |
|`description`|   string  |          not null         |
|  `price`    |  t.float  |      not null, indexed    |
 
index on `name`, `unique: true`
<br/>
index on `ticker`, `unique: true` 
<br/>
index on `price`
<br/>

### `watchlists`
|**column name**|**data type**|           **details**               |
| :-----------:|:---------:|:--------------------------------------:|
|    `id`      |  integer  |          not null, primary key         |
|``company_id``|  integer  | not null, indexed, foreign key, unique |
|``watcher_id``|  integer  | not null, indexed, foreign key, unique |
|  ``user_id`` |  integer  | not null, indexed, foreign key, unique |
|``created_at``|  datetime |                not null                |
|``updated_at``|  datetime |                not null                |

index on `company_id` references `company`
<br/>
index on `watcher_id` references a watching `user`
<br/>
index on `user_id` references a `user`

### `transactions`
| **column name**|**data type** |         **details**         |
|:--------------:|:---------:|:------------------------------:|
|      `id`      |  integer  |      not null, primary key     |
|    `user_id`   |  integer  | not null, indexed, foreign key |
|  `company_id`  |  integer  | not null, indexed, foreign key |
|     `date`     |    date   |            not null            |
|`purchase_price`|   float   |            not null            |
|   `quantity`   |  integer  |            not null            |
|  `created_at`  |  datetime |            not null            |
|  `updated_at`  |  datetime |            not null            |

index on `user_id` references `user`
<br/>
index on `company_id` references `company`
<br/>