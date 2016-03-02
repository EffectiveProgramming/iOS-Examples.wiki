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

At the heart of a custom transition animation is the context. More specifically, it is important to understand that when a transition begins, it has access to what is known as the _container view_. This container view is pre-populated with the _from_ view which is eventually removed by the operating system upon calling `transitionContext.transitionComplete(...)`.

Note that the _container view_ does not, itself, go away, only the _from view_ that was placed within it. It is up to you to add the _to view_ to the container in an _animated_ sort of way. This is important to understand. The _view controller transitioning_ API doesn't actually give you animation, it gives you an API within which YOU manually perform your animations. This is a good thing since you get to explore and dive deeper into animations understanding.

## References

- Ray Wenderlich's [iOS Animation Tutorial: Custom View Controller Presentation Transitions](http://www.raywenderlich.com/113845/ios-animation-tutorial-custom-view-controller-presentation-transitions)