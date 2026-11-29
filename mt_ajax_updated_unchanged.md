## Auto-generated Example

```php
add_filter(
   'mt_ajax_updated_unchanged',
    function( $sprintf_url ) {
        // Your code here.
        return $sprintf_url;
    }
);
```

## Parameters

- `$sprintf_url`

## Files

- [src/mt-ajax.php:162](https://github.com/joedolson/my-tickets/blob/master/src/mt-ajax.php#L162)
```php
apply_filters( 'mt_ajax_updated_unchanged', sprintf( __( "Cart not changed. <a href='%s'>Checkout</a>", 'my-tickets' ), $url ) )
```



[← All Hooks](Hooks)
