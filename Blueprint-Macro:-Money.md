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
