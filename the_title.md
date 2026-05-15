
Filter the event title as shown on tickets.

## Auto-generated Example

```php
add_filter(
   'the_title',
    function(
        {string} $post_title,
        {object} $ticket
    ) {
        // Your code here.
        return $post_title;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$post_title` The event title.
- *`{object}`* `$ticket` The ticket object.

## Returns

`{string}` 

## Files

- [src/mt-templating.php:573](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L573)
```php
apply_filters( 'the_title', apply_filters( 'mt_the_title', $ticket->post_title, $ticket ), $ticket_id )
```



[← All Hooks](Hooks)
