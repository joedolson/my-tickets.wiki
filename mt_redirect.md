
Force add to cart redirect. Return 1 to override plugin settings and redirect to the shopping cart after tickets are added to the cart.

## Auto-generated Example

```php
add_filter(
   'mt_redirect',
    function( {string} $redirect ) {
        // Your code here.
        return $redirect;
    }
);
```

## Parameters

- *`{string}`* `$redirect` Boolean value as string: 1 or 0.

## Returns

`{string}` Boolean value as string: 1 or 0.

## Files

- [src/my-tickets.php:481](https://github.com/joedolson/my-tickets/blob/master/src/my-tickets.php#L481)
```php
apply_filters( 'mt_redirect', $redirect )
```



[← All Hooks](Hooks)
