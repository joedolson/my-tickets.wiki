
Filter money formatting.

## Auto-generated Example

```php
add_filter(
   'mt_money_format',
    function(
        {string} $output,
        {float} $price,
        {string} $space,
        {string} $symbol
    ) {
        // Your code here.
        return $output;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$output` Money amount formatted as string.
- *`{float}`* `$price` Original value.
- *`{string}`* `$space` Space character in use.
- *`{string}`* `$symbol` Currency symbol.

## Files

- [src/my-tickets.php:1117](https://github.com/joedolson/my-tickets/blob/master/src/my-tickets.php#L1117)
```php
apply_filters( 'mt_money_format', $output, $price, $space, $symbol )
```



[← All Hooks](Hooks)
