**Acceptance**

Usually when get approval, verification, certification or requests, we have some sort of basic information we want to store. 

For instance, when I want to apply a leave, I want to store is it accepted or not, at what time it is approved or reject, who's the approver? and possibily some remarks. 

So `acceptance` can be read as `is_approved`, `approved_at`, `approved_by` and `approved_remarks`.

Basically it will create for columns with it's own responsbility:

1. `is_` - A boolean type, good for quick check, true or false.
2. `_at` - A date time type, good for storing when the event occured.
3. `_by` - A FK to users table by default intention, but you may add `referenceOn` to other table if you need to. This is basically to know who did the acceptance.
4. `_remarks` - Of course, a remark for the event.

```php
$table->addAcceptance('approved');
$table->addAcceptance('rejected');
$table->addAcceptance('applied');
$table->addAcceptance('requested');
```

**Is (previously known as Acted Status)** 

Starting from v2.0.0, `$table->actedStatus()` macro will be deprecated. 

It's replaced by `$table->is()`.

```php
$table->is('active'); // is_active
$table->is('rejected'); // is_rejected
```

You may pass second argument to change the `is_` prefix.

```php
$tabe->is('active', ''); // active
```

**At (previously known as Acted At)**

You want to store date time of the act event.

```php
$table->at('approved');
$table->at('rejected');
$table->at('activated');
```

To change the suffix `_at`, you can pass at second argument:

```php
$table->at('approved', '_datetime'); // approved_datetime
```

**By (previously known as Acted By)**

You want to store who's did that action. This macro have few arguments:

Following will use `belongsTo` macro:

```php
$table->by('approved');
$table->by('rejected');
$table->by('activated');
```

Following will use `nullableBelongsTo` macro:

```php
$table->by('approved', true);
$table->by('rejected', true);
$table->by('activated', true);
```

Following will use `nullableBelongsTo`, referring to table `customers`:

```php
$table->by('approved', true, 'customers');
$table->by('rejected', true, 'customers');
$table->by('activated', true, 'customers');
```