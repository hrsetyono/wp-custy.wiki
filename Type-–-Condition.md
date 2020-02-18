Wrap other options to only appear when the condition is fulfilled

```php
custy_rand_id() => [
  'type' => 'ct-condition',
  'condition' => [ 'sidebar_type' => 'type-2 | type-4' ],
  'options' => [
    'option1' => [ ... ],
    'option2' => [ ... ],
  ],
],
```

## `condition`

Accepts an array of option_id and it's expected value.

**RESPONSIVE CONDITION**

```
[ 'wp_customizer_current_view' => 'mobile' ]
```

Can be mobile, tablet, or desktop
