## Show tab number instead of a favicon.

```css
.container {
    counter-reset: tab-idx;
}

.container-tab::before {
    counter-increment: tab-idx;
    content: counter(tab-idx) ". ";
}

/* hide favicon */
.favicon {
    display: none;
}
```