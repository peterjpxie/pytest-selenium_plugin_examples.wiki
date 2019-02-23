Welcome to the pytest-selenium_plugin_examples wiki!

A web test automation framework example using pytest-selenium plugin along with pytest-html, which demonstrates the following features:
* HTML report embedded screenshots for assert failures AND exceptions like element not found!
* Browser type is defined in pytest.ini and can be overwritten in pytest CLI parameters.
* setup to start browser, teardown to close browser is already taken care by pytest-selenium plugin framework.
* webdriver browser and common settings (fixtures) are defined in conftest.py, and you can move to test files if you like.
* Exceptions will cause test to fail and terminate just as assert failure.

# Set up
1. Install Python3
2. Install required packages by pip3

`pip3 install -U pytest`

`pip3 install -U selenium`

`pip3 install -U pytest-html`

`pip3 install -U pytest-selenium`

# Run
Download the code, and run 'pytest' in the same folder. More options are defined in pytest.ini or you can overwrite in CLI parameters.

`pytest`
