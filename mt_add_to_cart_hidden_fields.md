
Filter hidden fields added to My Tickets add to cart form.

## Auto-generated Example

```php
add_filter(
   'mt_add_to_cart_hidden_fields',
    function(
        string $hidden,
        int $event_id
    ) {
        // Your code here.
        return $hidden;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$hidden` HTML output. Default empty.
- *`int`* `$event_id` Event ID.

## Returns

`string` 

## Files

- [src/mt-add-to-cart.php:305](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L305)
```php
apply_filters( 'mt_add_to_cart_hidden_fields', '', $event_id )
```



[← All Hooks](Hooks)
