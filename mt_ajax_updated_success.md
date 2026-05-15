## Auto-generated Example

```php
add_filter(
   'mt_ajax_updated_success',
    function( $message.$append ) {
        // Your code here.
        return $message.$append;
    }
);
```

## Parameters

- `$message.$append`

## Files

- [src/mt-ajax.php:162](https://github.com/joedolson/my-tickets/blob/master/src/mt-ajax.php#L162)
```php
apply_filters( 'mt_ajax_updated_success', $message . $append )
```



[← All Hooks](Hooks)
