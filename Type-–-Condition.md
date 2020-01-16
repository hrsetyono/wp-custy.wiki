Wrap other options to only appear when the condition is fulfilled

```php
blocksy_rand_md5() => [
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
