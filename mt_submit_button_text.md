
Filter the submit button text.

## Auto-generated Example

```php
add_filter(
   'mt_submit_button_text',
    function(
        string $text,
        string $current_gate
    ) {
        // Your code here.
        return $text;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$text` Submit button text.
- *`string`* `$current_gate` Active gateway.

## Returns

`string` 

## Files

- [src/mt-cart.php:868](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L868)
```php
apply_filters( 'mt_submit_button_text', $text, $current_gate )
```

- [src/mt-cart.php:915](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L915)
```php
apply_filters( 'mt_submit_button_text', $text, $current_gate )
```



[← All Hooks](Hooks)
