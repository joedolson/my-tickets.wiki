
Filter the handling ticket based on gateway selected.

## Auto-generated Example

```php
add_filter(
   'mt_handling_total',
    function(
        {float|int} $handling,
        {float|int} $original,
        {string} $gateway
    ) {
        // Your code here.
        return $handling;
    },
    10,
    3
);
```

## Parameters

- *`{float|int}`* `$handling` Cart handling fee after gateway settings applied.
- *`{float|int}`* `$original` Cart handling fee from settings.
- *`{string}`* `$gateway` Selected gateway.

## Returns

`{float|int}` 

## Files

- [src/mt-add-to-cart.php:1145](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L1145)
```php
apply_filters( 'mt_handling_total', $handling, $original, $gateway )
```



[← All Hooks](Hooks)
