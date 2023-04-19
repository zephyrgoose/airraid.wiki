<h1>Documentation</h1>
<p>This project consists of several Python scripts that enable you to capture and analyze wireless network data. The main purpose of these scripts is to enable and disable monitor mode on a wireless interface, collect data about nearby wireless networks, calculate the chances of cracking the networks, and display a summary of the collected data.</p>

<h2>monitor_mode.py</h2>
<p>monitor_mode.py is responsible for managing monitor mode on the specified wireless interface. It provides the following functions:</p>

<ul>
  <li><code>enable_monitor_mode(iface)</code>: This function takes a wireless interface as its argument and attempts to enable monitor mode on it. If monitor mode is successfully enabled, power management is disabled for the interface, and the interface name is returned. If monitor mode cannot be enabled, power management is re-enabled, and the function returns None.</li>
  <li><code>disable_monitor_mode(mon_iface)</code>: This function takes a wireless interface in monitor mode as its argument and disables monitor mode. After disabling monitor mode, power management is re-enabled on the interface.</li>
  <li><code>disable_power_management(iface)</code>: This function takes a wireless interface as its argument and disables power management for that interface.</li>
  <li><code>enable_power_management(iface)</code>: This function takes a wireless interface as its argument and enables power management for that interface.</li>
</ul>

<h2>interface_manager.py</h2>
<p>interface_manager.py is responsible for managing wireless interfaces on the system. It provides the following functions:</p>

<ul>
  <li><code>get_wireless_interfaces()</code>: This function returns a list of available wireless interfaces on the system.</li>
  <li><code>select_wireless_interface(interfaces)</code>: This function takes a list of available wireless interfaces as its argument and prompts the user to select one. The selected interface is then returned.</li>
</ul>

<h2>bulk_accumulator.py</h2>
<p>bulk_accumulator.py is the main script that utilizes the functions provided by other scripts to enable monitor mode, capture wireless network data, and display a summary of the collected data. The main function in this script, <code>main()</code>, performs the following steps:</p>

<ol>
  <li>Get a list of available wireless interfaces.</li>
  <li>Prompt the user to select a wireless interface.</li>
  <li>Enable monitor mode on the selected interface.</li>
  <li>Capture wireless network data.</li>
  <li>Save the captured data in a JSON file.</li>
  <li>Disable monitor mode.</li>
  <li>Calculate and display a summary of the collected data.</li>
</ol>

<h2>bulk_accumulator_functions.py</h2>
<p>bulk_accumulator_functions.py contains various utility functions required by bulk_accumulator.py to accomplish its tasks. These functions include:</p>

<ul>
  <li>Functions to save the captured data in CSV and JSON formats.</li>
  <li>Functions to parse the captured data.</li>
  <li>Functions to calculate the chances of cracking the wireless networks.</li>
  <li>Functions to display the summary of the collected data.</li>
</ul>

<p>For detailed information about each function, refer to the comments within the bulk_accumulator_functions.py script.</p>
