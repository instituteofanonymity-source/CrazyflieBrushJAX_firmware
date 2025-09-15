# Firmware for Paper How to Model Your Crazyflie Brushless

ATTENTION: To allow the Crazyflie to flip, we turned off the emergency shutdown when it tumbles. We included a different emergency shutdown. Once the connection between Crazyflie and Crazyswarm 2 is lost for more than 0.5s, the Crazyflie powers itself off, i.e., for an emergency shutdown simply unplug the Crazyradio from your PC. (The Crazyflie checks how for how long it did not receive a position measurement). However, the current emergency shutdown only works with Crazyswarm in combination with a Motion Capture System. **The shutdown does not work when using this firmware in combination with local position meassurements, such as Lighthouse or Loco.**


# Entrance Points
Go to src/modules/src/controller/controller_nn.c or controller_nn_flip.c.
To activate the nn controller, switch to controller 6. 
To activate the roll speed controller, activate controller 7. 