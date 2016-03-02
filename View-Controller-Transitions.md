## Relevant Protocols and Classes

- `UIViewControllerAnimatedTransitioning`
- `UIViewControllerTransitioningDelegate`
- `UIViewController`

## High Level Usage

- the animation occurs in a class that conforms to `UIViewControllerAnimatedTransitioning`
- the instance of `UIViewControllerAnimatedTransitioning` used for a transition must be returned by the inbound view controller's `transitionDelegate: UIViewControllerTransitioningDelegate`
- often, the outbound view controller` conforms to said `UIViewControllerTransitioningDelegate`

```
class FirstViewController: UIViewController, UIViewControllerTransitioningDelegate {

    func foo() {
        // &hellip;
        let inboundViewController = &hellip;
        inboundViewController.transitioningDelegate = transitioningDelegate
        self.presentViewController(inboundViewController, &hellip;
        // &hellip;
    }

    func animationControllerForPresentedController(&hellip;) {
        return &hellip;
    }

}
```
