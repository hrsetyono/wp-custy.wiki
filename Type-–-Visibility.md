```
'sidebar_visibility' => [
  'label' => __( 'Visibility' ),
  'type' => 'ct-visibility',
  'design' => 'block',
  'setting' => [ 'transport' => 'postMessage' ],
  'value' => [
    'desktop' => true,
    'tablet => false,
    'mobile => false,
  ],
  'choices' => blocksy_ordered_keys([
    'desktop' => __( 'Desktop' ),
    'tablet' => __( 'Tablet' ),
    'mobile' => __( 'Mobile' ),
  ]),
],
```

**READ MORE:**

- About `choices` parameter. [Click here](Parameter-–-Choices)