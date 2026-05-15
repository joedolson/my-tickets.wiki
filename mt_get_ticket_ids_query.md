
Customize arguments for events to show with the [tickets] shortcode.

## Auto-generated Example

```php
add_filter(
   'mt_get_ticket_ids_query',
    function( {array} $args ) {
        // Your code here.
        return $args;
    }
);
```

## Parameters

- *`{array}`* `$args` An array of arguments passed to WP_Query.

## Returns

`{array}` 

## Files

- [src/mt-tickets.php:156](https://github.com/joedolson/my-tickets/blob/master/src/mt-tickets.php#L156)
```php
apply_filters( 'mt_get_ticket_ids_query', $args )
```



[← All Hooks](Hooks)
