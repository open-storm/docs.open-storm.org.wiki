## FAQ

### Which SoC do I use?

The perfect-cell firmware is designed to work with the [Cypress CY8C58888LTI-LP097](http://www.cypress.com/part/cy8c5888lti-lp097). This is a PSoC 5LP device.

### What sensor communication protocols are supported?

The device supports both analog and digital sensors. Digital sensors are typically programmed to communicate through UART or I2C.

## Caveats and Gotchas

* When programming the PSoC using a miniprog, you can either use external (battery) power OR you can supply power through the miniprog. Do not supply power from both the miniprog and battery at the same time, or else you may damage the board.