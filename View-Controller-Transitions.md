## Relevant Protocols and Classes

- `UIViewControllerAnimatedTransitioning`
- `UIViewControllerTransitioningDelegate`
- `UIViewController`

## High Level Usage

- animation generally occurs in a class that conforms to `UIViewControllerAnimatedTransitioning`
- the instance of `UIViewControllerAnimatedTransitioning` used for a transition is typically returned by a `UIViewControllerTransitioningDelegate` which is set on the `UIViewController`
- often, the outbound view controller` conforms `UIViewControllerTransitionDelgate` and is set on the inbound view controller's transitionDelegate property

```
inboundViewController.transitioningDelegate = transitioningDelegate
```
