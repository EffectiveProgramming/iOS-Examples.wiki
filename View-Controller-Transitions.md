## Relevant Protocols and Classes

- `UIViewControllerAnimatedTransitioning`
- `UIViewControllerTransitioningDelegate`
- `UIViewController`
- `UIViewControllerContextTransitioning`

## UIViewControllerAnimatedTransitioning

- the animation occurs in a class that conforms to `UIViewControllerAnimatedTransitioning`

```
import UIKit

class MyAnimatedTransition: NSObject, UIViewControllerAnimatedTransitioning {
    
    func transitionDuration(transitionContext: UIViewControllerContextTransitioning?) -> NSTimeInterval {
        return ...
    }

    func animateTransition(transitionContext: UIViewControllerContextTransitioning) {
        ...
    }
    
}
```

## UIViewControllerTransitioningDelegate

- the instance of `UIViewControllerAnimatedTransitioning` used for a transition must be returned by the inbound view controller's `transitionDelegate: UIViewControllerTransitioningDelegate`
- often, the outbound view controller` conforms to said `UIViewControllerTransitioningDelegate`

```
class FirstViewController: UIViewController, UIViewControllerTransitioningDelegate {

    private let transition = MyAnimatedTransition()

    func foo() {

        ...
        let inboundViewController = ...
        inboundViewController.transitioningDelegate = self
        self.presentViewController(inboundViewController, ...
        ...

    }

    func animationControllerForPresentedController(&hellip;) -> UIViewControllerAnimatedTransitioning {
        return transition
    }

}
```

## UIViewControllerContextTransitioning

At the heart of a custom transition animation is the context. More specifically, it is important to understand that when a transition begins, a temporary _container view_ is placed on top of the current screen. It is pre-populated with the _from_ view and it (the container view) is removed from the screen upon calling `transitionContext.transitionComplete(...)`.

Your custom animation happens in this temporary _container view_ which is eventually removed to eventually reveal the target view in it's final resting location.

## References

- Ray Wenderlich's [iOS Animation Tutorial: Custom View Controller Presentation Transitions](http://www.raywenderlich.com/113845/ios-animation-tutorial-custom-view-controller-presentation-transitions)