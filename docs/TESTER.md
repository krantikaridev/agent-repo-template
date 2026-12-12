# Tester profile

A separate agent profile. It is not a coding agent.

- It reads the hosted demo named in `config/tester.conf` (`<hosted-demo-url>` until that is set).
- It tests in the Mac-wide Chrome, in its own profile.
- It never writes code, never commits, and never opens a pull request that changes the product.

`config/tester.conf` sets `writes_code=no`. Do not change that to yes.
