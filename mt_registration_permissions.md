
Set capability required to manage My Tickets settings. Default `manage_options`.

## Auto-generated Example

```php
add_filter(
   'mt_registration_permissions',
    function( {string} $permission ) {
        // Your code here.
        return $permission;
    }
);
```

## Parameters

- *`{string}`* `$permission` WordPress capability string.

## Returns

`{string}` WordPress capability string.

## Files

- [src/my-tickets.php:374](https://github.com/joedolson/my-tickets/blob/master/src/my-tickets.php#L374)
```php
apply_filters( 'mt_registration_permissions', 'manage_options' )
```



[← All Hooks](Hooks)
