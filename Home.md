Welcome to the node-opcua wiki!

[[installing node-opcua server on raspberry]]

[[installing node-opcua or node-red on MacOS]]

[[installing node-opcua on your Android Phone with Termux]]


<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0; text-align: center;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-fefd{color:#000000;vertical-align:top;text-align: center;}
</style>
<table class="tg">
  <tr>
    <th><a href="https://github.com/node-opcua/node-opcua/wiki/installing-node-opcua-server-on-raspberry"><img src="https://maxcdn.icons8.com/Color/PNG/96/Logos/raspberry_pi-96.png" title="RapsberryPi" width="96"></a></th>
    <th><a href="https://github.com/node-opcua/node-opcua/wiki/installing-node-opcua-or-node-red-on-MacOS"><img src="https://maxcdn.icons8.com/iOS7/PNG/100/Operating_Systems/mac_os_filled-100.png" title="MacOS" width="96"></a></th>
    <th class="tg-fefd"><a href=""><img src="https://maxcdn.icons8.com/Color/PNG/96/Operating_Systems/windows8_copyrighted-96.png" title="Windows10" width="96"></a></th>
    <th class="tg-fefd"><a href=""><img src="https://maxcdn.icons8.com/Color/PNG/96/Operating_Systems/ubuntu-96.png" title="Ubuntu" width="96"></a>
</th>
    <th class="tg-fefd"><a href="https://github.com/node-opcua/node-opcua/wiki/installing-node-opcua-on-your-Android-Phone-with-Termux"><img src="https://maxcdn.icons8.com/Color/PNG/96/Operating_Systems/android_os_copyrighted-96.png"" title="Android" width="96"></a>
</th>
  </tr>
  <tr>
    <td class="tg-fefd"><a href="">Raspberry Pi</a></td>
    <td class="tg-fefd"><a href="">Mac OS</a></td>
    <td class="tg-fefd"><a href="">Windows</a></td>
    <td class="tg-fefd"><a href="">Ubuntu</a></td>
    <td class="tg-fefd"><a href="">Android</a></td>
  </tr>
</table>
[[certification progress]]

[[publicly available OPCUA servers]]

applications using node-opcua
-----------------------------

If you are using Node-OPCUA in one of your project, let us know !
Leave a description of your application here, provide an url to let us know more if you can..

 * **Raspberry Pi 2 IoT:** Lambton College Research / Industrial Web Apps - Sarnia, Ontario, Canada  
     Running node OPC UA server on a Raspberry Pi 2 exposing various sensor packages via wireless (WiFi/Cellular). The main purpose is to build sensors packages that can be deployed to remote locations and still be accessed by an in place OPC UA system. The biggest hurdle right now is my attempt to add HDA support. Any questions or comments can be addressed to [circuitjc@gmail.com](mailto:circuitjc@gmail.com?subject=nodeOPCUA)
 * **[Project Mi5](http://projectmi5.com/)**: A students project for agile mechatronical engineering, initiated by [ITQ GmbH](https://itq.de/). It currently involves students from the TU Munich (DE), University of Applied Sciences (AT), Universitat Ramon Lull (ES), Universidad de Vic (ES). We developed a modular machine that produces customized cookies and cocktails (batch-size one), substitutional for the production of any product consisting of solid or liquid materials (see: Video [Showcase Mi5](http://projectmi5.com/live/mi5virtualreality-and-realsteel-side-by-side/)).
In this machine we interface between PLCs of the production modules, the Process Tool, and the HMI with OPC UA. One major benefit of OPC UA is visible in our project, since we use all different PLC suppliers, namely Beckhoff, Bosch Rexroth, B&R and Siemens. All of which have their own implementation of a OPC UA server (which differ quite a lot sometimes).
Node-opcua is used for setting and reading variables. We use it for ordering products manually [HMI](https://github.com/ProjectMi5/HMI) or automated [CloudLinkWorker](https://github.com/ProjectMi5/CloudLinkWorker) and for controlling the machine.
Also we developed a mock OPC UA server in order to test our clients while the real PLCs are not present, which mimics the behaviour of our production modules [NodeModule](https://github.com/ProjectMi5/NodeModule). The latter is also used by other student teams around Europe in order to develop their own real world module, compatible with our interface. Any questions post to info@projectmi5.com.
 * ...
