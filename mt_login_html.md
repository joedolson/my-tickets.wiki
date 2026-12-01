## Auto-generated Example

```php
add_filter(
   'mt_login_html',
    function( $a_href_wp_login_url_>____a> ) {
        // Your code here.
        return $a_href_wp_login_url_>____a>;
    }
);
```

## Parameters

- `$a_href_wp_login_url_>____a>`

## Files

- [src/mt-cart.php:188](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L188)
```php
apply_filters( 'mt_login_html', '<a href="' . wp_login_url() . '">' . __( 'Log in', 'my-tickets' ) . '</a>' )
```



[← All Hooks](Hooks)
