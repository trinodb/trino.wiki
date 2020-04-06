# General

Please follow:
 - https://github.com/prestosql/presto#code-style
 - https://github.com/airlift/codestyle

This page is more about discussing code style nuances.

# Access
## Should/can private inner class have public members?

Yes, if they are part of the API of this class. For more, please see the discussion: https://github.com/prestosql/presto/pull/3302#discussion_r402458480