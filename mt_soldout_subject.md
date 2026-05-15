
Filter the "ticket sales sold out" email subject sent to administrators.

## Auto-generated Example

```php
add_filter(
   'mt_soldout_subject',
    function(
        {string} $subject,
        {int} $event
    ) {
        // Your code here.
        return $subject;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$subject` Email subject line.
- *`{int}`* `$event` Event Post ID.

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:964](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L964)
```php
apply_filters(
			'mt_soldout_subject',
			sprintf(
				// Translators: Name of event soldout.
				__( '%s has sold out. Ticket sales are now closed.', 'my-tickets' ),
				strip_tags( $title )
			),
			$event
		)
```



[← All Hooks](Hooks)
