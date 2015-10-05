## Custom filtes for WordPress

There are some custom filters from WordPress's validation functions.

### Post filters

* `the_content`
* `the_excerpt`
* `the_permalink`
* `the_postthumbnail`
* `the_author`
* `the_date`

For example:

Displays the content from the post.

```
{{ post | post_content }}
```

```
{{ "1234" | post_content }}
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