![](https://raw.github.com/hrsetyono/cdn/master/edje-blocksy/type-select.jpg)

```php
'contentLinkType' => [
  'label' => __( 'Content Link Type' ),
  'type' => 'ct-select',
  'value' => 'type-1',
  'view' => 'text',
  'design' => 'inline',
  'setting' => [ 'transport' => 'postMessage' ],
  'choices' => blocksy_ordered_keys( [
    'type-1' => __( '1 - Normal' ),
    'type-2' => __( '2 - Underline' ),
    'type-3' => __( '3 - Underline on Hover' ),
    'type-4' => __( '4 - Background on Hover' ),
  ] ),
],
```

**READ MORE:**

- About `choices` parameter - [Click here](Parameter-–-Choices)