Getting up and running with KoGrid should be as painless as possible, and that's the way we designed it!

Make sure you have jQuery, Knockout and the koGrid-x.x.x.js scripts loaded on your page!

1\. Setup a `DIV` as the container for KoGrid to bind to

```html
<div data-bind="koGrid: { data: myObsArray }"></div>
```

2\. Setup your ViewModel with an observableArray that you want KoGrid to bind to:

```javascript
var vm = {
    myObsArray: ko.observableArray([
        { firstName: 'John', lastName: 'Doe' },
        { firstName: 'Jane', lastName: 'Doe' }
    ])
};
```

3\. Call applyBindings like you already do

```javascript
ko.applyBindings(vm);
```