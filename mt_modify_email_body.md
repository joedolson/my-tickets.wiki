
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

- [src/mt-reports.php:1385](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1385)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-notifications.php:610](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L610)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-notifications.php:627](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L627)
```php
apply_filters( 'mt_modify_email_body', $body2, 'admin' )
```

- [src/mt-notifications.php:1033](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L1033)
```php
apply_filters( 'mt_modify_email_body', $body, 'admin' )
```

- [src/mt-cpt.php:133](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L133)
```php
apply_filters( 'mt_modify_email_body', $body )
```



[← All Hooks](Hooks)
