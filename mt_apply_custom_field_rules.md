
Filter the boolean value that indicates whether a custom field should be shown on an event.

## Auto-generated Example

```php
add_filter(
   'mt_apply_custom_field_rules',
    function(
        {bool} $return,
        {array} $field,
        {int} $event_id
    ) {
        // Your code here.
        return $return;
    },
    10,
    3
);
```

## Parameters

- *`{bool}`* `$return` True to return this field.
- *`{array}`* `$field` Array of custom field characteristics.
- *`{int}`* `$event_id` Event being displayed.

## Returns

`{bool}` 

## Files

- [src/mt-fields-api.php:132](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L132)
```php
apply_filters( 'mt_apply_custom_field_rules', $return, $field, $event_id )
```



[← All Hooks](Hooks)
