Available in these control types:

- ct-slider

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

### Set min/max when allowing all units

```php
'units' => blocksy_units_config( [
  [ 'unit' => 'px', 'min' => 14, 'max' => 72 ],
] ),
```