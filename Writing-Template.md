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

Variables by Advanced Custom Field is assigned as `acf`.

```
<p>{{ acf.my_field }}</p>
```

Also, you can use [The Repeater Fields](http://www.advancedcustomfields.com/add-ons/repeater-field/).

![](https://www.evernote.com/l/ABWJv_gheL5E4opcfhB4cm7oja9R12kjewYB/image.png)

```
<table class="table table-striped">
  <tr><th>Name</th><th>Price</th></tr>
  {% for fruit in acf.fruits %}
    <tr><td>{{ fruit.name }}</td><td class="price">{{ fruit.price | number_format }}</td></tr>
  {% endfor %}
</table>
```

Then:

![](https://www.evernote.com/l/ABXEaughf8BPLogS6S6sckTrzazjMv_ILaEB/image.png)