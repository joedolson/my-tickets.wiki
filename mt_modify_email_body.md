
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

- [src/mt-reports.php:1539](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1539)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-cpt.php:118](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L118)
```php
apply_filters( 'mt_modify_email_body', $body )
```

- [src/mt-notifications.php:668](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L668)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-notifications.php:1079](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L1079)
```php
apply_filters( 'mt_modify_email_body', $body, 'admin' )
```



[← All Hooks](Hooks)
