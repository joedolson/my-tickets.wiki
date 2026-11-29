
Filter the string describing the number of tickets remaining as a fraction.

## Auto-generated Example

```php
add_filter(
   'mt_tickets_remaining_discrete_text',
    function(
        string $default_text,
        int $remaining,
        int $tickets,
        bool $type_sales_closed
    ) {
        // Your code here.
        return $default_text;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$default_text` Original remaining tickets text.
- *`int`* `$remaining` Number of tickets remaining.
- *`int`* `$tickets` Number of tickets available.
- *`bool`* `$type_sales_closed` Whether ticket sales are closed.

## Returns

`string` 

## Files

- [src/mt-add-to-cart.php:717](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L717)
```php
apply_filters(
					'mt_tickets_remaining_discrete_text',
					// Translators: 1) Opening span tag; 2) number remaining as fraction e.g. 2/40, 3) closing span tag..
					__( '%1$s %2$s remaining%3$s', 'my-tickets' ),
					$remaining,
					$tickets,
					$type_sales_closed
				)
```



[← All Hooks](Hooks)
