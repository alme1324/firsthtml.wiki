# Intergration test Robot Framework
The integration tests of ESC+ consists of two parts:
- **Framework:** Contains the logic for controlling the hardware. Robot keywords library is implemented here which is later used in the test script.
- **Test script:** Contains test cases that are written using Gherkin syntax. The test cases are written using Robot Framework.

## Table of content

- [Test rig](#Test-rig)
- [Repos](#Repos)
- [Attachments](#Attachments)

## Test rig
The test rig consists of the following parts:
- **Raspberry Pi:** The test cases will be executed here.
- **A table leg:** Used for verification of test results.
- **DUT (device under test):** The device under test. In this case it is the Desk Connect.

The diagram [[1]](#draw.io) below illustrates the test rig setup:

<img src="https://user-images.githubusercontent.com/7389130/94554147-ef981b00-0259-11eb-924e-0fa2c403e580.png" alt="Test Rig Setup" width="700" height="500"/>

## Repos
|                 |           Links to repos                              |
| --------------- | ----------------------------------------------------- |
| **Framework**   | [Link to framework repo](Link to framework repo)      |
| **Test script** | [Link to test script repo](Link to test script repo)  |

## Attachments
- <a name="draw.io">[1]</a> [draw.io diagram](https://github.com/alme1324/firsthtml/files/5298764/test-structure.zip) - Draw.io project for test rig diagram