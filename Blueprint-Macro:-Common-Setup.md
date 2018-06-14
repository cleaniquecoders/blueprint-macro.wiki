There is always common setup of fields used in our application.

Following are those common setup. 

> p/s: If you think there's some other common setup, do submit your request / PR. :)

**FK for User**

```php
$table->user();
$table->user(true); // allow nullable
```

**Soft Delete**

Include `deleted_at` with `created_at` and `updated_at`.

```php
$table->standardTime();
```