This plugin only gives you the Header / Footer data. You need to implement the rendering yourself.

```
CustyBuilder::get_header( $header_id );
CustyBuilder::get_footer( $footer_id );
```

Each of these functions can only be run ONCE per page to avoid clashing CSS.

**PARAMS**

- `$header_id` / `$footer_id` (string)  

    By default there is only 1 Header / Footer with the ID of `main`. You can add more by following [this guide](Builder-–-Add-New-Type).

## Rendering with Timber

**1) Add the data to context:**

```php
$context['header'] = CustyBuilder::get_header( 'main' );
$context['footer'] = CustyBuilder::get_footer( 'main' );
```

**2) Loop the data:**

The data format [can be seen here](Builder-–-Add-New-Type). 

```twig
<header class="site-header" data-visible="desktop">
  {% for row in header.desktop if row.placements | length > 0 %}
    {% include 'header/_row.twig' %}
  {% endfor %}
</header>
<header class="site-header site-header--mobile" data-visible="mobile">
  {% for row in header.mobile if row.placements | length > 0 %}
    {% include 'header/_row.twig' %}
  {% endfor %}
</header>
```

```twig
{# header/_row.twig #}

<div data-row="{{ row.id }}" class="header-row">
  <div class="header-columns">
  
  {% for column in row.placements %}
    <div data-column="{{ column.id }}" class="header-column">
    {% for item_id in column.items %}

      {% include 'header/_' ~ item_id ~ '.twig' with header.items[item_id] only %}
    
    {% endfor %}
    </div>
  {% endfor %}

  </div>
</div>
```

**3) Create a template file for each Item:**

In the second snippet above, it will search for a file named after the Item's ID such as `header/_button.twig` or `header/_search.twig`.

For example:

```twig
{# header/_button.twig #}

<a href="{{ link }}"
  class="header-button button"
  data-id="button"
  {% if target == 'yes' %} target="_blank" {% endif %}>
  
  {{ text }}

</a>
```

-----

Check out [Edje Theme](https://github.com/hrsetyono/edje-wp-theme) for an example of how to render the Header & Footer.