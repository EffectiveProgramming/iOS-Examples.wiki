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

At the heart of a custom transition animation is the _transitionContext._ The _transitionContext_is passed into the `UIViewControllerAnimatedTransitioning.animateTransition:` method and provides access to the _from_ and _to_ views as well as what is known as the _container view_.

In the majority of cases, you simply add the _to_ view to the _container view_ in an animated sort of way. Note that the _container view_ is pre-populated with the _from_ view ... which is eventually removed by the operating system upon calling `transitionContext.transitionComplete(...)`.

To repeat:

- once you invoke `transitionContext.transitionComplete(...)`, the _container view_ does not, itself, go away - only the _from view_ that was placed within it goes away
- it is up to you to add the _to_ view to the container in an _animated_ sort of way. This is important to understand. The _view controller transitioning_ API doesn't actually give you animation, it gives you an API within which YOU manually perform your animations. This is a good thing since now, you aren't limited to a canned set of animations.
You get to explore and dive deeper into your animation understanding.

## References

- Ray Wenderlich's [iOS Animation Tutorial: Custom View Controller Presentation Transitions](http://www.raywenderlich.com/113845/ios-animation-tutorial-custom-view-controller-presentation-transitions)