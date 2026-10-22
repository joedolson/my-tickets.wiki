## Auto-generated Example

```php
add_filter(
   'mt_render_confirm',
    function(
        $confirm,
        $field
    ) {
        // Your code here.
        return $confirm;
    },
    10,
    2
);
```

## Parameters

- `$confirm`
- `$field`

## Files

- [src/mt-cart.php:429](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L429)
```php
apply_filters( 'mt_render_confirm', $confirm, $field )
```



[← All Hooks](Hooks)
