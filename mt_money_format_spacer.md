
Filter the character used to separate the currency symbol from the value.

## Auto-generated Example

```php
add_filter(
   'mt_money_format_spacer',
    function(
        {string} $space,
        {string} $price
    ) {
        // Your code here.
        return $space;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$space` Spacing character. Default empty string or single space.
- *`{string}`* `$price` Formatted price without currency symbols.

## Returns

`{string}` 

## Files

- [src/my-tickets.php:1104](https://github.com/joedolson/my-tickets/blob/master/src/my-tickets.php#L1104)
```php
apply_filters( 'mt_money_format_spacer', $space, $price )
```



[← All Hooks](Hooks)
