
Filter the "ticket sales sold out" email body sent to administrators.

## Auto-generated Example

```php
add_filter(
   'mt_soldout_body',
    function(
        {string} $body,
        {int} $event
    ) {
        // Your code here.
        return $body;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$body` Email body text.
- *`{int}`* `$event` Event Post ID.

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:984](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L984)
```php
apply_filters(
			'mt_soldout_body',
			sprintf(
				// Translators: Name of event closed; link to download list of purchase; link to download list of tickets.
				'<p>' . __( '%1$s has sold out, and ticket sales are now closed. <a href="%2$s">Download the purchases list</a> <a href="%3$s">Download the tickets list</a>', 'my-tickets' ) . '</p><p>' . $event_url . '</p>',
				strip_tags( $title ),
				$download,
				$tickets
			),
			$event
		)
```



[← All Hooks](Hooks)
