## Auto-generated Example

```php
add_filter(
   'mt_register_html',
    function( $a_href_wp_registration_url_>____a> ) {
        // Your code here.
        return $a_href_wp_registration_url_>____a>;
    }
);
```

## Parameters

- `$a_href_wp_registration_url_>____a>`

## Files

- [src/mt-cart.php:191](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L191)
```php
apply_filters( 'mt_register_html', "<a href='" . wp_registration_url() . "'>" . __( 'Create an account', 'my-tickets' ) . '</a>' )
```



[← All Hooks](Hooks)
