
Filter the hcard output in My Tickets.

## Auto-generated Example

```php
add_filter(
   'mt_hcard',
    function(
        {string} $html,
        {int} $location_id,
        {object} $ticket,
        {int} $event_id
    ) {
        // Your code here.
        return $html;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$html` HTML output of an hCard.
- *`{int}`* `$location_id` Location ID.
- *`{object}`* `$ticket` Ticket object.
- *`{int}`* `$event_id` Event ID.

## Returns

`{string}` 

## Files

- [src/mt-templating.php:917](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L917)
```php
apply_filters( 'mt_hcard', $html, $location_id, $ticket, $event_id )
```



[← All Hooks](Hooks)
