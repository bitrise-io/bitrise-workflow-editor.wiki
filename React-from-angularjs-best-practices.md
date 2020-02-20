# Best Practices

We are using [react2angular](https://github.com/coatue-oss/react2angular) lib which can expose a react component to an angular counterpart. like `<StepItem step={...} />` -> `<r-step-item step="step">` so we can use them in angular templates like any other directives (_note it's gonna be angular `component` not a directive!_). Though it  seems very neat and easy, we need to be aware of couple practices.

## Exposing typescript services to angular

With webpack we can simply export/import components or functions like this:

```javascript
```
