# Design Decisions
Certain design decisions have been made about this project, in order to reach pragmatic milestones faster.

## (No) Support for synchronous implementations
This project does not provide support for synchronous implementations, for two reasons:
1. Since queue operations tend to be almost exclusively I/O which greately benefit from the asynchronous model (while also being mature enough in the .net and the .net Core world), implementing a synchronous mode would require design concessions for that compatibility. The library has been designed in such a way so as to ignore any potential synchronisation context, which makes calling the `.Wait()` method or the `.Result` property on it safe, if required.
2. Additionally, whilst a synchronous message sending implementation is relatively trivial (albeit different from the async one), listening for messages is a whole different story.

## Wrapping of concrete implementations.
Certain Microsoft classes, such as `CloudQueue` and `CloudQueueMessag`e are sealed implementations that lack a backing interface. That makes unit testing scenarios difficult. The design of the project is handling it by going "around" it, using wrapping classes that can be properly mocked. This creates an additional burden when passing a Microsoft class to methods of this project, requiring calls to the `.Wrap()` extension method.
The wrapper implementations assume they go together. For example, `CloudQueueQwrapper`'s methods expects arguments of type `ICloudQueueMessage` to actually be `CloudQueueMessageWrapper`. This is not ideal, but it greatly improves testability, while only breaking compatibility with very unusual scenarios.