Eloquent will generate the SQL on the fly and send to database. We can examine the SQL sent to DB by enabling query log in mySql.

### Enable query log in mySql

- Edit file /etc/mysql/mysql.conf.d/mysqld.cnf: `nano /etc/mysql/mysql.conf.d/mysqld.cnf`

Remove comment of 2 lines:

`general_log_file        = /var/log/mysql/mysql.log`  
`general_log             = 1`

The query log file will be "/var/log/mysql/mysql.log"

- Restart mysql: 'sudo service mysql restart`

### Example sql statements for some Eloquent command

* Create a User

```php
$user = factory('App\User')->create();
```

> Prepare   insert into `users` (`name`, `email`, `password`, `remember_token`, `updated_at`, `created_at`) values (?, ?, ?, ?, ?, ?)  
> Execute   insert into `users` (`name`, `email`, `password`, `remember_token`, `updated_at`, `created_at`) values ('Mackenzie Carroll', 'lauryn76@example.net', 'y0$iZu8/HvAHttsNXdzAiH.6e0C4BFbIyQJM784BzjauvD5HqTQ3GR4C', '0f2UQL6ZNs', '2017-03-21 06:50:20', '2017-03-21 06:50:20')

* Count the articles of a User

```php
$count = $user->articles()->count();
```

> Prepare   select count(*) as aggregate from `articles` where `articles`.`user_id` = ? and `articles`.`user_id` is not null  
> Execute   select count(*) as aggregate from `articles` where `articles`.`user_id` = 24 and `articles`.`user_id` is not null

* Get articles of a User

```php
$articles = $user->articles()->get();
```

> Prepare   select * from `articles` where `articles`.`user_id` = ? and `articles`.`user_id` is not null  
> Execute   select * from `articles` where `articles`.`user_id` = 24 and `articles`.`user_id` is not null
