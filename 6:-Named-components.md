To add a child-component to your current component, you call `$this->addComponent();` and create a child-component instance which is accessible in `$this->childComponents`. These components are typically nameless components that will be outputted in a `for`-loop.

Sometimes you want to add a specific child-component for a special use. You want to add it and output at an individual position in your view. You could add it as the first component to `$this->addChildComponents` and then output the first child in your view. But the better way would be to add it as a named component:

```php
$this->addComponent('Tags', ['name' => 'tagcloud']);
```

The argument `name` identifies our `Tags`-instance as a named child-component. A named component will not be added to `$this->childComponents`, but it is individually accessible via `$this->getComponent('tagcloud')`. You can add multiple named child-components. The name of the components is not dependent on the component's class name. You can choose any name you want.

***

[**:arrow_right: Continue with 7: Global components**](https://github.com/Sebiworld/Twack/wiki/7:-Global-components)  
[:arrow_left: Back to 5: Services](https://github.com/Sebiworld/Twack/wiki/5:-Services)