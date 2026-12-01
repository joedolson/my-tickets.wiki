
Action triggered after purchaser email is sent.

## Auto-generated Example

```php
add_action(
   'mt_purchaser_email_sent',
    function(
        array $data,
        string $email,
        string $status,
        array $details,
        string $error,
        bool $resending
    ) {
        // Your code here.
    },
    10,
    6
);
```

## Parameters

- *`array`* `$data` Email data array.
- *`string`* `$email` Purchaser email.
- *`string`* `$status` Payment status.
- *`array`* `$details` Array containing purchase details.
- *`string`* `$error` Error message if email sending failed.
- *`bool`* `$resending` Whether this is a resend attempt.

## Files

- [src/mt-notifications.php:617](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L617)
```php
do_action( 'mt_purchaser_email_sent', $data, $email, $status, $details, $error, $resending )
```



[← All Hooks](Hooks)
