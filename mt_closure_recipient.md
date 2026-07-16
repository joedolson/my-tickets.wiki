
Filter the recipient of admin closure and sold out email notifications.

## Auto-generated Example

```php
add_filter(
   'mt_closure_recipient',
    function(
        string $email,
        int $event
    ) {
        // Your code here.
        return $email;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$email` Email address of recipient.
- *`int`* `$event` Event Post ID.

## Returns

`string` 

## Files

- [src/mt-notifications.php:1035](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L1035)
```php
apply_filters( 'mt_closure_recipient', $email, $event )
```



[← All Hooks](Hooks)
