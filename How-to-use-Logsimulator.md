Logsimulator is a software that reproduces data inputs from the robot from its camera and other sensors, in order to test the code for different applications such as image processing, etc.

## Setup:
1. copy "Config" folder from NaoTHSoccer to "NaoTHSoccer/dist/Native/"
2. place *.log file in "NaoTHSoccer/dist/Native/" (you can find one in the binaries in "/log/goto_ball_near_goal"

## Usage:
1. run $./logsimulator goto_ball_newar_goal.log
2. start RobotControl 
3. connect to localhost
You should be able to access simulated sensory input data now.
