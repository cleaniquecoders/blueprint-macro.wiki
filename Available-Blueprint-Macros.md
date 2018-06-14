Following are the available macros in this package and it's purposes.

# Mandatory fields

Following are the mandatory fields used for a table schema.

```php
$table->bigIncrements('id'); // Use this for non-reference table OR
$table->increments('id'); // Use this for reference table
$table->hashslug(); // always use this for both non-reference and reference table
$table->standardTime(); // always use this
```

# Other fields

Some other data types you can use, depends on the use case:

## Text Fields

```php
$table->label();
$table->name();
$table->name('first_name');
$table->name('last_name');
$table->code(); // need something to store as code like department code
$table->description(); 
$table->reference(); // use for reference doc like DBKL/CP/2018/06/0000001
$table->remarks();
$table->remarks('payment_remarks');
```

### Money

For money related, we use MoneyPHP (https://github.com/moneyphp/money).

Following are the macro available for the money related.

```php
$table->amount(); 
```

In case you need different field name. do keep practice add suffix _amount to keep things readable

```php
$table->amount('fee_amount');
```

## Acceptance - approved, rejected, requests, etc.


### Boolean based

```php
$table->is('active'); // a boolean value, and generated field will be like is_active
$table->is('migration'); // is_migration
$table->actedStatus('is_approved'); // alias to $table->is('approved');
```

> Please use `$table->is()` instead of `$table->actedStatus()` (soon will be deprecated)

### Actor Based

```php
$table->actedBy('approved_by');
```

### Time Based

```php
$table->actedAt('approved_at'); // date time when the action occured
```

### Use standard acceptance

```php
$table->addAcceptance('approved'); // combination of $table->actedBy('approved_by'); $table->actedAt('approved_at'); $table->actedStatus('is_approved'); $table->remarks('approved_remarks');
```

## Misc.

```php
$table->expired();
$table->percent();
```

# Foreign Keys

Use the following as necessary

## Belongs To

Following code will generate column named `user_id` and add FK constraint to the target table.

```php
$table->belongsTo('user_id', 'users'); 
```

## Nullable Belongs To

Following will generate column named `user_id`, and add FK constraint to the table. 

But the macro will allow `user_id` to be nullable.

```php
$table->nullableBelongsTo('user_id', 'users');
```