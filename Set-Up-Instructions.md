# Install Requirements
> Only tested in Windows 10/11

## Python
This project assumes you have a python environment installed and know how to install packages and launch .py scripts
* Code in this project was built and tested using `Python 3.11`

* Install dronekit and pymavlink:

    ```pip install dronekit pymavlink```

## Unreal Engine 5
Unreal Engine 5 instructions: https://www.unrealengine.com/en-US/download
> You'll need minimal UE5 knowledge to view your vehicle as it flies around the game environment

> An hour or two of YouTube tutorials should allow you to start customizing the unreal assets from this project using the blueprints system, as well as download and place environments and models from the Marketplace

> UE5 is generally free for personal use and for companies up to a certain size and revenue limit. Check their current terms of service for details
* Custom unreal assets (.uasset files) were built using `Unreal Engine 5.5.3`
  * *If you use an older version of Unreal Engine 5, the .uassets may not appear in your content drawer and you won't able to use them*

## ArduPilot SITL
ArduPilot SITL lets you simulate an ArduPilot vehicle: https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html

There are a few ways to launch SITL, but the easiest way is use to **Mission Planner**, the companion GCS for ArduPilot vehicles, which also allows lets you operate the vehicle. Start here to download and install: https://ardupilot.org/planner/docs/mission-planner-installation.html

> If you prefer simplicity, use Mission Planner. It launches with extra open ports, and had no issues connecting to Dronekit and didn't need WSL to run Mavproxy.

Other options include:
* A containerized version of SITL (there are several floating around if you search DockerHub, none worked as nicely as MissionPlanner's)
* Set up your own SITL: https://ardupilot.org/dev/docs/SITL-setup-landingpage.html#sitl-setup-landingpage
