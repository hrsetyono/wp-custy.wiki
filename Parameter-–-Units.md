Available in these control types:

- [Slider](Type-–-Slider)

# Usage

### Set specific units

```php
'units' => [
  [ 'unit' => 'px', 'min' => 14, 'max' => 72 ],
  [ 'unit' => 'rem', 'min' => 1, 'max' => 10 ],
]
```

### Allow all units

```php
'units' => blocksy_units_config(),
```

They are:

| Unit | Min | Max |
| --- | --- | --- |
| `px` | 0 | 40 |
| `em` | 0 | 30 |
| `rem` | 0 | 30 |
| `%` | 0 | 100 |
| `vw` | 0 | 100 |
| `vh` | 0 | 100 |
| `pt` | 0 | 100 |

### Set min/max when allowing all units

```php
'units' => blocksy_units_config( [
  [ 'unit' => 'px', 'min' => 14, 'max' => 72 ],
] ),
```