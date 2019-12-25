```php
'my_panel' => [
  'label' => __( 'My Panel' ),
  'type' => 'ct-panel',
  'setting' => [ 'transport' => 'postMessage' ], // prevent auto reload
  'inner-options' => [
    'option1' => [
      // ...
    ],
    'option2' => [
      // ...
    ],
    'option3' => [
      // ...
    ],
  ]
]
```

## Add On/Off Toggle

Inner Options only appear when the toggle is on

```php
'my_panel' => [
  'label' => __( 'My Panel' ),
  'type' => 'ct-panel',
  'switch' => true,  // add toggle
  'value' => 'no',   // default value. Either "yes" or "no"
  'setting' => [ 'transport' => 'postMessage' ],
  'inner-options' => [
    // ...
  ]
]
```