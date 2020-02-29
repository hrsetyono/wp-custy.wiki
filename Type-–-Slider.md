![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-slider.jpg)

```php
'h1Size' => [
  'label' => __( 'H1 Size' ),
  'type' => 'ct-slider',
  'responsive' => true,
  'units' => [
    'px' => [ 'min' => 14, 'max' => 72 ],
    'rem' => [ 'min' => 1, 'max' => 10 ],
  ],
  'css' => '--h1Size'
]
```
## `units` (Required)

Available units:

- `px`
- `em`
- `rem`
- `%`
- `vw`
- `vh`
- `pt`

## Value Format

**SINGLE VALUE**

```
'h1Size' => '48px',
```

**RESPONSIVE**

```
'h1Size' => [
  'desktop' => '48px',
  'tablet' => '40px',
  'mobile' => '32px',
],
```

If `responsive` is true, but only given single value, the tablet and mobile will use the same value.