This page will contain some easily adaptable snippets to be used with the Custom CSS setting.


### Hide tweet borders
```css
.stream-item, .tweet-detail-reply .stream-item, .compose-header {
    border-bottom: 0 !important;
  }

  .in-tweet-divider::before {
    background: rgba(0, 0, 0, 0.13);
  }
```

### Font size for a specific column

```css
.js-column.column:nth-child(n) {
  font-size: 25px;
}
```

Replace `n` by any number and `25px` by a CSS size. 
See:
- https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child
- https://developer.mozilla.org/en-US/docs/Web/CSS/font-size