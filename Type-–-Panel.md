![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-panel.jpg)

```php
'my_panel' => [
  'label' => __( 'My Panel' ),
  'type' => 'ct-panel',
  'inner-options' => [
    'option1' => [ ... ],
    'option2' => [ ... ],
    'option3' => [ ... ],
  ]
]
```

## Add On/Off Toggle

![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-panel-switch.jpg)

Inner Options only appear when the toggle is on

```php
'my_panel' => [
  'label' => __( 'My Panel' ),
  'type' => 'ct-panel',
  'switch' => true,
  'inner-options' => [
    'option1' => [ ... ],
    'option2' => [ ... ],
    'option3' => [ ... ],
  ]
]
```

## Value Format

```php
'my_panel' => 'no'
```

Either 'yes' or 'no'