# Running Linux on the Surface Laptop 1

Running Linux on the Surface Laptop 1 works generally very well. 
There is however one issue which (as far as I know) is device specific and described on an Intel CPU running Fedora 34.
A little bit of background: 
From what I gathered, there is a sensor called GEN1. And as soon it hits 52°C the CPU instantly throttles to 400MHz (the minimum frequency) for several seconds until temps have dropped. From what I found out this is part of the hardware protection and is obviously meant to protect the Pc from damage. However the reaction coded into the firmware is a massive over correction and there is a much better way to fix this. In essence we can tell the Surface Laptop to slow down long before it gets to that threshold, which gives us stable and prolonged performance.


## Thermal Throttling 
That's right! Under prolonged  moderate to heavy load I found my pc thermal throttle on me (ceckertz155). In this article I will walk you through the steps experience to find out if you do too and what to do about it. First get ThermalMonitor and make sure your in the power group (you need to in order to use ThermalMonitor):
`sudo gpasswd -a $USER power `
It is a GUI for the thermald daemon, which in turn is responsible for thermal management on Intel CPU's and is written by Intel. 
Thermald should come with your distro, if it is not installed and you have an Intel Cpu, get it. Intel themselves say you need it to operate an Intel cpu under Linux.  
Next get stress via your favorite package manager: `stress.x86_64 : A tool to put given subsystems under a
              : specified load` (or any other stress utility). 

Open up another command window and run 
`watch -n 2 lscpu`. This will show the clock speed of your processor (look under: `CPU MHz:  `).

Open Thermal Monitor, now you are ready. 
### The stress test
Run `stress -c 8`

This will make your CPU really, really busy and you should see temps jump up in ThermalMonitor almost immediately.


Let the stress test run for a couple of minutes. If suddenly the fan becomes very loud and the pc very slow and sluggish check the CPU clock speed. If you see `400MHz` your Pc is thermal throttling under heavy load.

### What to do about it
Insert this xml: [https://github.com/linux-surface/linux-surface/blob/master/contrib/thermald/thermal-cpu-cdev-order.xml](https://github.com/linux-surface/linux-surface/blob/master/contrib/thermald/thermal-cpu-cdev-order.xml). It's from the Linux Surface repository, it just lists the order of cooling devices thermald can use. This by itself will not fix the thermal throttling.
(I did it as root, but don't know if that is a requirement.)

Next up: Run (again as root) `# cat > thermal-conf.xml`, this will create a config file that overrides the default configuration, which caused us to be thermal throttled in the first place. 
Then paste this into the terminal window: 
`<ThermalConfiguration>
 <Platform>
   <Name>Override CPU default passive</Name>
   <ProductName>*</ProductName>
   <Preference>QUIET</Preference>
   <ThermalZones>
     <ThermalZone>
       <Type>cpu</Type>
       <TripPoints>
         <TripPoint>
           <SensorType>x86_pkg_temp</SensorType>
           <Temperature>90000</Temperature>
           <type>max</type>
         </TripPoint>
         <TripPoint>
	        <SensorType>GEN1</SensorType>
		 <Temperature>50000</Temperature>
		 <type>max</type>
        </TripPoint>
       </TripPoints>
     </ThermalZone>
 </ThermalZones>
</Platform>
</ThermalConfiguration>
`
Hit Control + D (twice) to save it. The config will make sure that the GEN1 sensor is cooler than 50°C (this is what the 50000 is for). 
I also capped the maximum cpu temperature at 90°C (x86_pkg_temperature). Overall this configuration is more on the conservative side, so feel free to tinker with the settings if you need more power. 

### Make sure thermald is happy: 
We want to make sure thermald is accepting our directions regarding thermal management. To do this reload thermald.
`# systemctl restart thermald`,
`# systemctl daemon-reload` and
`# systemctl restart thermald.service`.
Now, to make sure thermald is in fact happy run: 
`# systemctl status thermal.service`.
It should show `Active: active (running)` AND something like `Using config file /etc/thermald/thermal-conf.xml`. If there are any errors you need to troubleshoot.....

Lastly, run the stress test again to hopefully see no more thermal throttling. 
If you have any questions feel free to comment. 
