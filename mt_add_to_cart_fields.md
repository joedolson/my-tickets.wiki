
Filter visible fields added to My Tickets add to cart form. Inserted between standard fields and submit button.

## Auto-generated Example

```php
add_filter(
   'mt_add_to_cart_fields',
    function(
        {string} $fields,
        {int} $event_id
    ) {
        // Your code here.
        return $fields;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$fields` HTML output. Default empty.
- *`{int}`* `$event_id` Event ID.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:319](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L319)
```php
apply_filters( 'mt_add_to_cart_fields', '', $event_id )
```



[← All Hooks](Hooks)
