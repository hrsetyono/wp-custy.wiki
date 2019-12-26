```php
'related_posts_columns' => [
  'label' => __( 'Posts Per Row' ),
  'type' => 'ct-number',
  'value' => 3,
  'min' => 2,
  'max' => 4,
  'design' => 'inline',
  'setting' => [ 'transport' => 'postMessage' ],
],
```

**NOTE**

- If you need number with unit, use [Slider](Type-–-Slider) instead.