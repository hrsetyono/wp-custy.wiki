![](https://raw.github.com/hrsetyono/cdn/master/edje-blocksy/type-checkboxes.jpg)

```php
'font_subset' => [
  'label' => __( 'Google Fonts Subset' ),
  'type' => 'ct-checkboxes',
  'attr' => [ 'data-columns' => 'no-gap' ],
  'allow_empty' => true,
  'choices' => blocksy_ordered_keys( [
    'latin-ext' => __( 'Latin Ext' ),
    'vietnamese' => __( 'Vietnamese' ),
    'cyrillic' => __( 'Cyrillic' ),
    'cyrillic-ext' => __( 'Cyrillic Extended' ),
    'greek' => __( 'Greek' ),
    'greek-ext' => __( 'Greek Extended' ),
  ] ),
  'value' => [
    'latin-ext' => true,
    'vietnamese' => false,
    'cyrillic' => false,
    'cyrillic-ext' => false,
    'greek' => false,
    'greek-ext' => false,
  ],
  'setting' => [ 'transport' => 'postMessage' ],
]
```

**READ MORE:**

- About `choices` parameter - [Click here](Parameter-–-Choices)