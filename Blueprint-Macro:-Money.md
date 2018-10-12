For money related information, we use [MoneyPHP](https://github.com/moneyphp/money).

So, most of related column use big integer format. You can use:

```php
$table->amount();
$table->amount('fee_amount'); // override default amount name
```

You may want to store small amount of money, you can use:

```php
$table->smallAmount();
$table->smallAmount('fee_amount'); // override default amount name
```

Starting [v2.2.1](https://github.com/cleaniquecoders/blueprint-macro/tree/v2.2.1), we added support for decimal data type instead of integer. Following are the usage:

```php
/**
 * This will create a column with decimal data type, precision of 8 and scale of 2 and column name money.
 **/
$table->money();

/**
 * This will create a column with decimal data type, precision of 8 and scale of 2 and column name price.
 **/
$table->money('price');

/**
 * This will create a column with decimal data type, precision of 18 and scale of 2 and column name price.
 **/
$table->money('price', 18);

/**
 * This will create a column with decimal data type, precision of 18 and scale of 4 and column name price.
 **/
$table->money('price', 18, 4);
```