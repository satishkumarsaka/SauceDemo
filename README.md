# POM_Framework

This project tests valid login, add-to-cart and checkout functionality as well as invalid login functionality on SauceDemo website

# Structure

This framework is structured using page object model that separates page interactions from test logic into two folders, pages and tests.

The pages folder contains six page files, login page, inventory page, cart page, info page, overview page and complete page. Each page file holds locators and actions for that page.

The tests folder contains actual test cases as well as conftest file that handles browser setup and teardown.

**test_checkout_flow**: This test verifies full checkout flow by logging in, adding a product, filling in user details and placing the order.
**test_invalid_login**: This test verifies that entering wrong credentials displays correct error message.

# How to Run

python3 -m pytest tests/ -v

