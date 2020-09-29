# Intergration test Robot Framework
The integration tests of ESC+ consists of two parts:
- **Framework:** Contains the logic for controlling the hardware. Robot keywords library is implemented here which is later used in the test script.
- **Test script:** Contains test cases that are written using Gherkin syntax. The test cases are written using Robot Framework.

## Table of content

- [Test rig](#Test-rig)
- [Repos](#Repos)

## Test rig
The test rig consists of the following parts:
- **Raspberry Pi:** The test cases will be executed here.
- **A table leg:** Used for verification of test results.
- **DUT (device under test):** The device under test. In this case it is the Desk Connect.

The diagram below illustrates the test rig setup:
![Test Rig Setup](https://user-images.githubusercontent.com/7389130/94547558-b195f980-024f-11eb-91ab-aec49d2430f6.png)

## Repos
| Framework       | <span style="font-weight:normal">[Link to framework repo](Link to framework repo)</span>   |
| **Test script** | [Link to test script repo](Link to test script repo)                                       |