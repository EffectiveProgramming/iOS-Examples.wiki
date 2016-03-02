## Relevant Protocols and Classes

- `UIViewControllerAnimatedTransitioning`
- `UIViewControllerTransitioningDelegate`
- `UIViewController`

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
## References

- Ray Wenderlich's [iOS Animation Tutorial: Custom View Controller Presentation Transitions](http://www.raywenderlich.com/113845/ios-animation-tutorial-custom-view-controller-presentation-transitions)