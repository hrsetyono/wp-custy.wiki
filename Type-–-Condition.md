Wrap other options to only appear when the condition is fulfilled

```php
custy_rand_id() => [
  'condition' => [ 'sidebar_type' => 'type-2 | type-4' ],
  'options' => [
    'option1' => [ ... ],
    'option2' => [ ... ],
  ],
],
```

## `condition`

Accepts an array of option_id and it's expected value.

**SPECIAL CONDITION**

1. Only appear when the view is desktop / tablet / mobile:

    ```
    'condition' => [ 'wp_customizer_current_view' => 'mobile' ]
    ```
