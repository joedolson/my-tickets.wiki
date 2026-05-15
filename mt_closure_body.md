
Filter the "ticket sales closed" email body sent to administrators.

## Auto-generated Example

```php
add_filter(
   'mt_closure_body',
    function(
        {string} $body,
        {int} $event,
        string {string}
    ) {
        // Your code here.
        return $body;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$body` Email body text.
- *`{int}`* `$event` Event Post ID.
- *`string`* `{string}` $type Message type. 'has-sales' or 'no-sales'. Other variable names: `$no_sales`, `$has_sales`

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:926](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L926)
```php
apply_filters( 'mt_closure_body', sprintf( __( 'Online ticket sales for %1$s are now closed with no online sales.', 'my-tickets' ), $title ), $event, 'no-sales' )
```

- [src/mt-notifications.php:939](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L939)
```php
apply_filters(
				'mt_closure_body',
				sprintf(
					// Translators: Name of event closed; link to download list of purchase; link to download list of tickets.
					'<p>' . __( 'Online ticket sales for %1$s are now closed. <a href="%2$s">Download the purchases list</a> <a href="%3$s">Download the tickets list</a>', 'my-tickets' ) . '</p><p>' . $event_url . '</p>',
					$title,
					$download,
					$tickets
				),
				$event,
				'has-sales'
			)
```



[← All Hooks](Hooks)
