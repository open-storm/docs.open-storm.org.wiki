## Overview of open storm architecture

![System Architecture Overview](https://s3.us-east-2.amazonaws.com/mdbartos-img/open-storm/overview_diagram.svg)

The diagram above illustrates the architecture of the open storm
platform. System components can be divided into two basic categories: (i) hardware
components and (ii) server-side components. Hardware components include the
sensor node and its attached sensors and actuators. Server-side components
include the server environment, which contains tools for storing, accessing,
processing and interpreting sensor data.

### Device-side

* [Sensor node hardware](https://github.com/open-storm/docs.open-storm.org/wiki/Schematic:-%22perfect-cell%22-sensor-node-board)
* [Sensor node firmware](https://github.com/open-storm/docs.open-storm.org/wiki/Firmware)

### Server-side
<ul>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions">Triggers and alerts</a>
<ul>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#network-health-alerts">Network health alerts</a>
<ul>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#generic-write-detection">Generic write detection</a></li>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#battery-voltage-monitor">Battery voltage monitor</a></li>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#deadmans-switch">Deadman's switch</a></li>
</ul>
</li>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#data-forwarding">Data forwarding</a>
<ul>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#forward-measurements-to-another-database-on-the-influxdb-instance">Forwarding measurements to another database</a></li>
</ul>
</li>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#real-time-control">Real-time control</a>
<ul>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Subscriptions#pid-controller">PID controller</a></li>
</ul>
</li>
</ul>
</li>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Update-system">Update system</a>
<ul>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Update-system#identity-updates">Identity updates</a></li>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Update-system#parameter-updates">Parameter updates</a></li>
	<li><a href="https://github.com/open-storm/docs.open-storm.org/wiki/Update-system#remote-triggers">Remote triggers</a></li>
</ul>
</li>
</ul>
