
Filter array of available currencies. Currencies available vary depending on payment gateway used.

## Auto-generated Example

```php
add_filter(
   'mt_currencies',
    function( {array} $currencies ) {
        // Your code here.
        return $currencies;
    }
);
```

## Parameters

- *`{array}`* `$currencies` Array of currencies available.

## Returns

`{array}` 

## Files

- [src/mt-payment-settings.php:397](https://github.com/joedolson/my-tickets/blob/master/src/mt-payment-settings.php#L397)
```php
apply_filters(
		'mt_currencies',
		array(
			'USD' => array(
				'symbol'      => '$',
				'description' => __( 'U.S. Dollars ($)', 'my-tickets' ),
			),
			'EUR' => array(
				'symbol'      => '€',
				'description' => __( 'Euros (€)', 'my-tickets' ),
			),
			'AUD' => array(
				'symbol'      => 'A $',
				'description' => __( 'Australian Dollars (A $)', 'my-tickets' )
// ...
```



[← All Hooks](Hooks)
