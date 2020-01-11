![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-number.jpg)

```php
'cards_per_row' => [
  'label' => __( 'Cards Per Row' ),
  'type' => 'ct-number',
  'min' => 2,
  'max' => 5,
],
```

**IMPORTANT**

- This returns a number without unit.
- If you need number with a unit, use [Slider](Type-–-Slider) instead.

## Value Format

```php
cards_per_row => 3
```