
Hook to add custom fields.

## Auto-generated Example

```php
add_filter(
   'mt_custom_fields',
    function(
        {array} $fields,
        {string} $context
    ) {
        // Your code here.
        return $fields;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$fields` Array of custom fields. Default empty.
- *`{string}`* `$context` Where is this function being called. Input, cart, ticket, receipt, etc.

## Returns

`{array}` 

## Files

- [src/mt-fields-api.php:52](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L52)
```php
apply_filters( 'mt_custom_fields', $fields, $context )
```



[← All Hooks](Hooks)
