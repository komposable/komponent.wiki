# Cookbook

## How to render a component from a controller action? (not in a view)

```ruby
def show
  render html: helpers.component("button")
end
```