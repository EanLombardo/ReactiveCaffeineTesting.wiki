ReactiveCaffeineTesting includes several matchers in order to make testing Observables easy.

Since the TestSubscriber records all events using RXJava's  Notification system, the matchers used for assertions and waits for TestSubcriber are NotificationMatchers and are provided, for the complete list of NotificationMatchers see the [Javadoc](http://eanlombardo.github.io/ReactiveCaffeineTesting/com/rxc/matchers/NotificationMatchers.html)

matchers for Throwables are also provided via the ThrowableMatchers class. These are useful for matching error events with TestSubscriber, for a full list of throwable matchers see the [Javadoc](http://eanlombardo.github.io/ReactiveCaffeineTesting/com/rxc/matchers/ThrowableMatchers.html)