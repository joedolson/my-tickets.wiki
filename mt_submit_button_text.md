
Filter the submit button text.

## Auto-generated Example

```php
add_filter(
   'mt_submit_button_text',
    function(
        {string} $text,
        {string} $current_gate
    ) {
        // Your code here.
        return $text;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$text` Submit button text.
- *`{string}`* `$current_gate` Active gateway.

## Returns

`string` 

## Files

- [src/mt-cart.php:778](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L778)
```php
apply_filters( 'mt_submit_button_text', $text, $current_gate )
```

- [src/mt-cart.php:820](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L820)
```php
apply_filters( 'mt_submit_button_text', $text, $current_gate )
```



[← All Hooks](Hooks)
