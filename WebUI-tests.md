# Running Tests

1. Install selenium library:

    ``pip install selenium``

2. Download the webui package from git.

2. Run tests:

    ``python webui/test_st2web.py [host port]``

By default, the tests will try to run on _localhost:9101_. To run tests on a different environment, specify host and port as arguments for the test.

# Tests

Tests use ``unittest`` framework. Currently 2 tests are available in the package:

## Test setup and teardown

Each test starts the browser, navigates to WebUI and logs in before running the test.
At the end of each test the browser is closed.

## test_run_action

1. Navigates to Actions tab
2. Starts ``core.local`` action, which executes ``uname`` command.
3. Waits for the Executions list to change to Status ``Succeeded``.
4. Switches to History and verifies the Status and Output of the command (expecting ``Succeeded`` and ``Linux``)

## test_web_trigger

1. Navigates to Rules tab
2. Checks that ``examples.webhook_file`` is ``Enabled``
3. Issues an HTTP request, similar to one shown on Quick Start guide to activate the webhook. The request carries a unique ID, which makes sure the right request is checked in the history.
4. Switches to History and verifies that the Status is ``Succeeded`` and Trigger Payload contains a unique ID, issued in previous step.

# Concepts

