
Filter the recipient of admin closure and sold out email notifications.

## Auto-generated Example

```php
add_filter(
   'mt_closure_recipient',
    function(
        {string} $email,
        {id} $event
    ) {
        // Your code here.
        return $email;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$email` Email address of recipient.
- *`{id}`* `$event` Event Post ID.

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:1006](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L1006)
```php
apply_filters( 'mt_closure_recipient', $email, $event )
```



[← All Hooks](Hooks)
