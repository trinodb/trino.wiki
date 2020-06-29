# General

Please follow:
 - https://github.com/prestosql/presto#code-style
 - https://github.com/airlift/codestyle

This page is more about discussing code style nuances.

# Access
## Should/can private inner class have public members?

Yes, if they are part of the API of this class. For more, please see the discussion: https://github.com/prestosql/presto/pull/3302#discussion_r402458480

# Mocking

We avoid using mocking libraries like Mockito. These libraries encourage testing specific call sequences, interactions, and other internal behavior, which leads to fragile tests. They also make it possible to mock complex interfaces or classes, which hides the fact that these classes are not (easily) testable. We prefer to write mocks by hand, which forces code to be written in a certain testable style.