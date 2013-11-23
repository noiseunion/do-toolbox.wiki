Utility for preloading images.

### preloadImages(urls [, callback])

#### Params

- `urls` - Array of urls or single url
- `callback` - Function fired once all images have been loaded

#### Examples
```coffeescript
urls = ['http://www.google.com/logos/2012/bob_ross12-hp.jpg', 'http://www.google.com/logos/2012/earhart12-hp.jpg']
window.utilityBox.preloadImages urls
```

```coffeescript
urls = 'http://www.google.com/logos/2012/bob_ross12-hp.jpg'
window.utilityBox.preloadImages urls, ->
  alert 'All images loaded'
```