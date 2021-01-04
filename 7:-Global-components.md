Normally you can get very far with the classic concept: Each component only knows its children, so those components that were inside of the class via `$this->addComponent()`. Components can share code and data with a service.

But there are a few cases, in which you want to directly access and influence a component from a component that did not initialize it and is not directly linked with it. Twack allows you to make a component global and therefore accessible from every other component.

```php
<?php
namespace ProcessWire;

class General extends TwackComponent {
  public function __construct($args) {
    parent::__construct($args);

    $this->addComponent('Header', [
      'globalName' => 'header'
    ]);

    $this->addComponent('Footer', [
      'globalName' => 'footer'
    ]);
  }
}
```

You see, we have a global Header and a global Footer now. It could be useful to influence them from within other components. This (useless) component will, as an example, change the header's color. So, if any `ImageView` is initialized on our page, the header will be green.

```php
<?php
namespace ProcessWire;

class ImageView extends TwackComponent {
  public function __construct($args) {
    parent::__construct($args);

    $header = $this->getGlobalComponent('header');
    $header->changeColorTo('green');
  }
}
```

***

[**:arrow_right: Continue with 8: Ajax-Output**](https://github.com/Sebiworld/Twack/wiki/8:-Ajax-Output)  
[:arrow_left: Back to 6: Named components](https://github.com/Sebiworld/Twack/wiki/6:-Named-components)