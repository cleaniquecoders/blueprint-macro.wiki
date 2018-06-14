Other than default `id` as identifier of a record, you can use other options like the following:

**Hashslug**

Create a unique string with length of 64.

```php
$table->hashslug();
$table->hashslug(128); // 128 characters of hashslug
```

**UUID**

```php
$table->uuid();
$table->uuid(32); // 32 characters of uuid
```

**Slug**

Similar to WordPress Slug. Useful for tagging, or create sluggable URL

```php
$table->slug();
```