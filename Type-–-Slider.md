![](https://raw.github.com/hrsetyono/cdn/master/edje-blocksy/type-slider.jpg)

```php
'h1Size' => [
  'label' => __( 'H1 Size' ),
  'type' => 'ct-slider',
  'responsive' => true,
  'units' => [
    'px' => [ 'min' => 14, 'max' => 72 ],
    'rem' => [ 'min' => 1, 'max' => 10 ],
  ]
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

If responsive, tablet and mobile will use the same value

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