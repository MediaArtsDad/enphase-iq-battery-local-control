# Testing v0.4.2

Version 0.4.2 fixes scheduler reads on D8.3.5427 and retains the Automatic sign-in changes from 0.4.1. See [issue #5](https://github.com/chinedu40/enphase-iq-battery-local-control/issues/5) for the affected gateway and [issue #3](https://github.com/chinedu40/enphase-iq-battery-local-control/issues/3#issuecomment-7597533163) for the earlier sign-in test.

## Installation and read-only checks

1. Back up your Home Assistant configuration and the installed `/config/custom_components/enphase_local_control` folder. Keep the existing integration entry.
2. Update through Marketplace or HACS. For a manual update, replace the installed component folder with `custom_components/enphase_local_control` from the release ZIP. Restart Home Assistant. Check that diagnostics show **0.4.2** and that your existing entities are available.
3. Check the battery charge, operating mode and token expiry sensors. On D8.3.5427, confirm that setup completes with the existing token and that the operating mode stays available across at least two polling cycles. Leave the battery switches and overrides alone throughout the check.
4. To test Automatic sign-in, use **Reconfigure → Automatic** with **Remember credentials** off. Confirm that Home Assistant connects and reads the battery charge. If it fails, record the displayed error, then cancel reconfiguration and verify that the previous token still works.

For a public report, include the integration version, Home Assistant version, gateway firmware and displayed error code. Keep credentials, tokens, cookies, serial numbers and raw responses private. To roll back, restore the backed-up component folder and restart Home Assistant.

## Developer checks

Use Python 3.14.2 or newer in a clean virtual environment. Run these checks from the repository root.

```sh
python -m pip install -r requirements-test.txt
python -m pytest
ruff check .
ruff format --check .
```

The suite blocks external sockets. Tests exercise scheduler reads, login and token errors, response parsing, credential handling and mode control. The earlier gateway issue can be checked with a working manual JWT by reading the scheduler and mode sensors. Authentication testing does not require a battery command.
