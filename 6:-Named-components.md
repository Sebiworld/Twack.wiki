To add a child-component to your current component, you call `$this->addComponent();` and create a child-component instance which is accessible in `$this->childComponents`. These components are typically nameless components that will be outputted in a `for`-loop.

Sometimes you want to add a specific child-component for a special use. You want to add it and output at an individual position in your view. You could add it as the first component to `$this->addChildComponents` and then output the first child in your view. But the better way would be to add it as a named component:

```php
$this->addComponent('Tags', ['name' => 'tagcloud']);
```

The argument `name` identifies our `Tags`-instance as a named child-component. A named component will not be added to `$this->childComponents`, but it is individually accessible via `$this->getComponent('tagcloud')`. You can add multiple named child-components. The name of the components is not dependent on the component's class name. You can choose any name you want.

Since version 2.3.0 it is also possible to organize child-components in component-lists. A common example would be to collect all header-components, all footer-components and all section-components in your global layout-component and output them at the right positions in your layout. You simply need to add a ‚list‘ arg to the `addComponent` call to make the component be added to a component-list:

```php
$this->addComponent('Widgets', ['list' => 'footer']);
$this->addComponent('SecondaryMenu', ['list' => 'footer']);
$this->addComponent('Tags', ['list' => 'footer']);
```

Output the components in your view like this:

```php
<footer>
<?php
	if(!empty($this->componentLists->footer)){
		foreach ($this->componentLists->footer as $component) {
			echo $component;
		}
	}
?>
</footer>
```

***

[**:arrow_right: Continue with 7: Global components**](https://github.com/Sebiworld/Twack/wiki/7:-Global-components)  
[:arrow_left: Back to 5: Services](https://github.com/Sebiworld/Twack/wiki/5:-Services)