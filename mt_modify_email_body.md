
Filter the recipient of admin closure and sold out email notifications.

## Auto-generated Example

```php
add_filter(
   'mt_modify_email_body',
    function(
        string $email,
        int $event = null
    ) {
        // Your code here.
        return $email;
    }
);
```

## Parameters

- *`string`* `$email` Email address of recipient.
- *`int`* `$event` Event Post ID.

## Files

- [src/mt-reports.php:1504](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1504)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-cpt.php:133](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L133)
```php
apply_filters( 'mt_modify_email_body', $body )
```

- [src/mt-notifications.php:664](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L664)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-notifications.php:1077](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L1077)
```php
apply_filters( 'mt_modify_email_body', $body, 'admin' )
```



[← All Hooks](Hooks)
