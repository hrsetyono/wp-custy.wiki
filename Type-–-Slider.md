![](https://raw.github.com/hrsetyono/cdn/master/edje-blocksy/type-slider.jpg)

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

**READ MORE:**

- About `units` parameter - [Click here](Parameter-–-Units).

## Shorthand if only PX unit

You can skip the `units` parameter then add `min`, `max`, and `defaultUnit`:

```php
'h1Size' => [
  'label' => __( 'H1 Size' ),
  'type' => 'ct-slider',
  'responsive' => true,
  'defaultUnit' => 'px',
  'min' => 14,
  'max' => 72,
  'value' => [
    'mobile' => 32,
    'tablet' => 40,
    'desktop' => 48,
  ],
]
```