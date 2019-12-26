Available in:

- [Slider](Type-–-Slider)

# Usage

### Allow some units

```php
'units' => [
  [ 'unit' => 'px', 'min' => 14, 'max' => 72 ],
  [ 'unit' => 'rem', 'min' => 1, 'max' => 10 ],
],
```

### Allow only 1 unit

Replace the `units` parameter with `defaultUnit`, `min`, and `max`:

```php
'h1Size' => [
  'label' => __( 'H1 Size' ),
  'type' => 'ct-slider',
  'responsive' => true,
  'defaultUnit' => '%',
  'min' => 50,
  'max' => 100,
  'value' => 75,
],
```

### Allow all units

```php
'units' => blocksy_units_config(),
```

The units with their default value are:

| Unit | Min | Max |
| --- | --- | --- |
| `px` | 0 | 40 |
| `em` | 0 | 30 |
| `rem` | 0 | 30 |
| `%` | 0 | 100 |
| `vw` | 0 | 100 |
| `vh` | 0 | 100 |
| `pt` | 0 | 100 |

### Allow all units, but override min/max

```php
'units' => blocksy_units_config( [
  [ 'unit' => 'px', 'min' => 14, 'max' => 72 ],
] ),
```