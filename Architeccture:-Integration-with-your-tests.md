Lowkey Vault integration is no different than the classical scenario when test use test doubles to test the system under test.

1. Tests set up the test doubles
1. The system under test is started using the test doubles
1. Tests are executed
1. Test doubles are cleaned up during tear down

Please see the diagram below to see how simple it is:

![Test components](https://github.com/nagyesta/lowkey-vault/raw/main/.github/assets/LowkeyVaultArchitecture-Test-components.png)