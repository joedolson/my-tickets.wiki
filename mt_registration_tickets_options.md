
Filter ticketing options available.

## Auto-generated Example

```php
add_filter(
   'mt_registration_tickets_options',
    function( {array} $options ) {
        // Your code here.
        return $options;
    }
);
```

## Parameters

- *`{array}`* `$options` Array of available ticket types.

## Returns

`{array}` 

## Files

- [src/mt-ticketing-settings.php:160](https://github.com/joedolson/my-tickets/blob/master/src/mt-ticketing-settings.php#L160)
```php
apply_filters(
									'mt_registration_tickets_options',
									array(
										'printable' => __( 'Printable', 'my-tickets' ),
										'eticket'   => __( 'E-tickets', 'my-tickets' ),
										'postal'    => __( 'Postal Mail', 'my-tickets' ),
										'willcall'  => __( 'Pick up at box office', 'my-tickets' ),
									)
								)
```

- [src/mt-cpt.php:176](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L176)
```php
apply_filters(
					'mt_registration_tickets_options',
					array(
						'printable' => __( 'Printable', 'my-tickets' ),
						'eticket'   => __( 'E-tickets', 'my-tickets' ),
						'postal'    => __( 'Postal Mail', 'my-tickets' ),
						'willcall'  => __( 'Pick up at box office', 'my-tickets' ),
					)
				)
```



[← All Hooks](Hooks)
