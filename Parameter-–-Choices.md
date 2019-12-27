Available to use in:

- [Select](Type-–-Select)
- [Checkboxes](Type-–-Checkboxes)
- [Visibility](Type----Visibility)

# Usage

Pass in an array that has `key` and `value` index:

```php
'choices' => [
  [ 'key' => 'val1', 'value' => __( 'Label 1' ) ],
  [ 'key' => 'val2', 'value' => __( 'Label 2' ) ],
  [ 'key' => 'val3', 'value' => __( 'Label 3' ) ],
],
```

### Cleaner Way

Use associative array combined with special function:

```php
'choices' => blocksy_ordered_keys([
  'val1' => __( 'Label 1' ),
  'val2' => __( 'Label 2' ),
  'val3' => __( 'Label 3' ),
]);
```

That function will convert the associative array into normal array.