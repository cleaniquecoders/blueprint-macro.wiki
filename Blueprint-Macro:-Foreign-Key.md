Foreign Key(FK) is a common setup where you need a thing, belongs to something and adding FK require some setups.

But with `addForeign`, that some setups, has been simplified.

**User Cases**

1. You need to setup a post belongs to a user. Add the following in your `posts` migration file.

```php
$table->addForeign('users');
```

This will add `user_id`, in the `posts` table and the relationship of the `posts` table and `users` table automatically. 

Easy setup right?

2. Probably you need custom FK name.

Above code are equivalent to previous implementation:

```php
$table->addForeign('users', ['fk' => 'customer_id']);
```

3. You want it to be nullable

```php
$table->addForeign('users', ['nullable' => true]);
```

4. You want FK as Big Integer (case where you tons of data)

```php
$table->addForeign('users', ['bigInteger' => true]);
```

5. And lastly, probably you reference id, is not the default `id`.

```php
$table->addForeign('users', ['reference' => 'profile_id']);
```

**Other FK Related Macros**

```php
$table->addForeign('users');
$table->addNullableForeign('users');
$table->referenceOn('user_id', 'users', 'id');
$table->belongsTo('user_id', 'users', 'id');
$table->nullableBelongsTo('user_id', 'users', 'id');
```

**TIPS**

```php
$table->user(); // same as $table->addForeign('users');
$table->user(true); // same as $table->addForeign('users', ['nullable' => true]);
```