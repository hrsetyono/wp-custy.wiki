Add an ON / OFF toggle.

```php
'open_in_new_tab' => [
  'label' => __( 'Open in New Tab?' ),
  'type' => 'ct-switch',
]
```

**NOTE**

Usually used in conjunction with [Conditional Options](Type-–-Condition).

```php
custy_rand_id() => [
  'condition' => [ 'open_in_new_tab' => 'yes' ],
  'options' => [
    'option1' => [ ... ],
    'option2' => [ ... ],
  ]
],
```

## Value Format

Either `yes` or `no`.

```php
'open_in_new_tab' => 'yes' 
```