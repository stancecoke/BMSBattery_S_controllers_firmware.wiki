# The control state

When connecting via BluOSEC or enabling diagnostics the controller reports its state via *ui16_control_state*
In the BluOSEC App you can see the state field after swiping vertically over the "Trip monitor" pane which will switch through 3 views, "Trip monitor","Phase/Hall infos" and "Details"

## The control state values

Control state is to be considered bitwise.

When not braking, bits have the following meaning: