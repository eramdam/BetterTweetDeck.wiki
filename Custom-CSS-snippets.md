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