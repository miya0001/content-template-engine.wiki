## Custom filtes for WordPress

There are some custom filters from WordPress functions.

### Post filters

* `the_content`
* `the_excerpt`
* `the_permalink`
* `the_postthumbnail`
* `the_author`
* `the_date`

For example:

```
{{ post | the_postthumbnail }}
```

```
{{ "1234" | the_excerpt }}
```

Displays the date from the post.

```
{{ post | the_date( 'Y-m-d' ) }}
```

### Validation

* `esc_html`
* `esc_attr`
* `esc_textarea`
* `esc_url`
* `esc_js`

For example:

```
{{ post.post_title | esc_html }}
```

## Default filters

See [Twig documentation](http://twig.sensiolabs.org/documentation).