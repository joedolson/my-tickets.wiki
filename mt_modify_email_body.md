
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

## Returns

`string` 

## Files

- [src/mt-notifications.php:614](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L614)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```

- [src/mt-notifications.php:631](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L631)
```php
apply_filters( 'mt_modify_email_body', $body2, 'admin' )
```

- [src/mt-notifications.php:1037](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L1037)
```php
apply_filters( 'mt_modify_email_body', $body, 'admin' )
```

- [src/mt-cpt.php:133](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L133)
```php
apply_filters( 'mt_modify_email_body', $body )
```

- [src/mt-reports.php:1508](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1508)
```php
apply_filters( 'mt_modify_email_body', $body, 'purchaser' )
```



[← All Hooks](Hooks)
