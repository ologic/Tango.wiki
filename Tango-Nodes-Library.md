# Tango Nodes
The Tango Nodes library is collection of Views, Nodes and Publishers that are used to create ROS apps that use/publish data from the Tango's various sensors.

## Depth

## Vio
The Classes useful to publish VIO data over ROS are contained in the com.ologicinc.rostango.TangoNodes.vio package.

List of Classes:

- TangoOdomPublisher
    - Uses ConnectedNode as well as Rraw Vio data to publish an Odometry message
- TangoPosePublisher
    - Uses ConnectedNode as well as Rraw Vio data to publish an Pose message
- TangoTfPublisher
    - Uses ConnectedNode as well as Rraw Vio data to publish an TF message
- VioNode
    - Gets Vio Data and passes it to the three publishers.
