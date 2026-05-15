
Filter the available array of countries for shipping addresses.

## Auto-generated Example

```php
add_filter(
   'mt_shipping_countries',
    function(
        array $countries,
        string $country
    ) {
        // Your code here.
        return $countries;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$countries` Array of available countries.
- *`string`* `$country` Currently selected country, if any.

## Files

- [src/mt-cart.php:630](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L630)
```php
apply_filters( 'mt_shipping_countries', $countries, $country )
```



[← All Hooks](Hooks)
