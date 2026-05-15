
Filter the "ticket sales closed" email subject sent to administrators.

## Auto-generated Example

```php
add_filter(
   'mt_closure_subject',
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

- [src/mt-notifications.php:914](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L914)
```php
apply_filters(
			'mt_closure_subject',
			sprintf(
				// Translators: Name of event being closed.
				__( 'Ticket sales for %s are now closed', 'my-tickets' ),
				$title
			),
			$event
		)
```



[← All Hooks](Hooks)
