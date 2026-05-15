
Filter the recipient of admin closure and sold out email notifications.

## Auto-generated Example

```php
add_filter(
   'mt_modify_email_body',
    function(
        {string} $email,
        {id} $event = null
    ) {
        // Your code here.
        return $email;
    }
);
```

## Parameters

- *`{string}`* `$email` Email address of recipient.
- *`{id}`* `$event` Event Post ID.

## Files

- [src/mt-reports.php:1385](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1385)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-notifications.php:585](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L585)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-notifications.php:602](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L602)
```php
apply_filters( 'mt_modify_email_body', $body2, 'admin' )
```

- [src/mt-notifications.php:1008](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L1008)
```php
apply_filters( 'mt_modify_email_body', $body, 'admin' )
```

- [src/mt-cpt.php:133](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L133)
```php
apply_filters( 'mt_modify_email_body', $body )
```



[← All Hooks](Hooks)
