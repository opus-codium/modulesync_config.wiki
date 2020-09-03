This process is WIP and expected to be adjusted.

1. Update the module version 
1. Update the ChangeLog `FUTURE_VERSION=xxx bundle exec rake changelog`
1. Ensure the documentation is up-to-date `bundle exec rake strings:generate:reference` (should be enforced by CI)
1. Open a Pull-Request with these changes, ensure the test suite succeeds
1. Tag and push the new release