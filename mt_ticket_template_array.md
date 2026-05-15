
Filter the data used to draw event templates in the [tickets] shortcode.

## Auto-generated Example

```php
add_filter(
   'mt_ticket_template_array',
    function( {array} $data ) {
        // Your code here.
        return $data;
    }
);
```

## Parameters

- *`{array}`* `$data` Merged array of stored event data and post object as array.

## Returns

`{array}` 

## Files

- [src/mt-shortcodes.php:196](https://github.com/joedolson/my-tickets/blob/master/src/mt-shortcodes.php#L196)
```php
apply_filters( 'mt_ticket_template_array', array_merge( $event_data, $post ) )
```



[← All Hooks](Hooks)
