<hr>

### bool input_get_button
* uint8_t controller
* uint8_t button

Returns state of given button on given controller (true = pressed).

<hr>

### bool* input_get_buttons

* uint8_t controller

Returns pointer to array of button states of given controller.

<hr>

### bool input_is_available

* uint8_t controller

Returns state of given controller (true = connected).

<hr>

### bool* input_get_availability

* void
Returns pointer to array of controller states.

<hr>

### void input_change_freq

* uint16_t freq
Changes controller clock frequency to <freq> Hz.

<hr>