## Variables

### Variables from $post object

$post is assigned by default to the template.

You can use `post` as `$post` in your template like following.

```
<p>{{ post.post_title }}</p>
```

Then:

```
<p>Hello World!</p>
```

### Variables from custom field

If you would set a custom field,

![](https://www.evernote.com/l/ABX6xxRsIeBKlamZSirmOPnz-cuEri4ZUHYB/image.png)

Then you can write template like following.

```
<h2>{{ post.event_title }}</h2>
```

### Variables from Advanced Custom Field

```
<p>{{ acf.my_field }}</p>>
```