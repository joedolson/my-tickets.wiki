## Auto-generated Example

```php
add_filter(
   'mt_get_message_text',
    function(
        string $_div_class___context__type_mt_message___p__return__p___div_,
        $context,
        $type
    ) {
        // Your code here.
        return $_div_class___context__type_mt_message___p__return__p___div_;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$_div_class___context__type_mt_message___p__return__p___div_`
- `$context`
- `$type`

## Files

- [src/mt-add-to-cart.php:1353](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L1353)
```php
apply_filters( 'mt_get_message_text', "<div class='$context $type mt-message'><p>$return</p></div>", $context, $type )
```



[← All Hooks](Hooks)
