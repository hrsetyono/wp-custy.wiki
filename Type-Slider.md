```php
'h1Size' => [
  'label' => __( 'H1 Size' ),
  'type' => 'ct-slider',
  'responsive' => true,
  'value' => [
    'mobile' => 32,
    'tablet' => 40,
    'desktop' => 48,
  ],
  'units' => [
    [ 'unit' => 'px', 'min' => 14, 'max' => 72 ],
    [ 'unit' => 'rem', 'min' => 1, 'max' => 10 ],
  ]
]
```

Read explanation about `units` parameter [here](Parameter-UNITS).