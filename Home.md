<h1>Modules</h1>
<h2>wifi_scanner.py</h2>
<p><strong>scan_wifi_networks(interface, scan_duration):</strong> Scans Wi-Fi networks and collects information about each network (SSID, BSSID, channel, and encryption type).</p>
<p><strong>parse_network_data(scan_output):</strong> Parses the output of the scanning tool and extracts relevant network details.</p>
<p><strong>display_networks(network_list):</strong> Prints the list of discovered networks and their details in a user-friendly format.</p>
<h2>password_cracking_accelerator.py</h2>
<p><strong>perform_oui_lookup(BSSID):</strong> Performs OUI lookups to identify device manufacturers based on MAC addresses (BSSID).</p>
<p><strong>password_cracking_accelerator(manufacturer):</strong> Provides default password schemes for known manufacturers and device models to accelerate the password cracking process.</p>
<p><strong>load_default_passwords_database():</strong> Loads a database or CSV file containing default password schemes for various manufacturers and models.</p>
<h2>password_cracker.py</h2>
<p><strong>crack_wifi_password(target_network_details, wordlist_file, additional_settings):</strong> Integrates with a password-cracking tool like Aircrack-ng or Hashcat to perform dictionary attacks on the target network (with permission).</p>
<p><strong>prepare_cracking_command(target_network_details, wordlist_file, additional_settings):</strong> Constructs the command for the password-cracking tool based on the input parameters.</p>
<p><strong>parse_cracking_output(cracking_output):</strong> Parses the output of the password-cracking tool and extracts the cracked password, if successful.</p>
<p><strong>display_cracking_status(cracking_status):</strong> Prints the status of the password-cracking attempt, including the cracked password if successful.</p>
<h2>main.py</h2>
<p><strong>main():</strong> The main function that ties all the other modules together, orchestrating the Wi-Fi security demonstration process and handling user interaction.</p>
<p><strong>validate_inputs():</strong> Validates the user input, ensuring that required parameters are provided and correctly formatted.</p>
<p><strong>print_instructions():</strong> Prints instructions for the user to follow while using the Wi-Fi security demonstration tool.</p>