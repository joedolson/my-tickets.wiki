
Filter submitted data after cart update.

## Auto-generated Example

```php
add_filter(
   'mt_add_to_cart_ajax_field_handler',
    function(
        {array} $saved,
        {array} $submit
    ) {
        // Your code here.
        return $saved;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$saved` Array containing a `success` and `cart` element.
- *`{array}`* `$submit` Array of data submitted from form.

## Returns

`{array}` 

## Files

- [src/mt-ajax.php:153](https://github.com/joedolson/my-tickets/blob/master/src/mt-ajax.php#L153)
```php
apply_filters( 'mt_add_to_cart_ajax_field_handler', $saved, $submit )
```



[← All Hooks](Hooks)
