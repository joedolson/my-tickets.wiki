
Modify a custom field's characteristics prior to rendering.

## Auto-generated Example

```php
add_filter(
   'mt_field_parameters',
    function(
        {array} $field,
        {int} $event_id
    ) {
        // Your code here.
        return $field;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$field` Array of field information.
- *`{int}`* `$event_id` The event being rendered.

## Returns

`{array}` 

## Files

- [src/mt-fields-api.php:158](https://github.com/joedolson/my-tickets/blob/master/src/mt-fields-api.php#L158)
```php
apply_filters( 'mt_field_parameters', $field, $event_id )
```



[← All Hooks](Hooks)
