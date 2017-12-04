The ethernet has static ip: 192.168.3.10

User: pi

Pass: halogenlampe

# Setup
The setup scripts are stored in /home/pi/workspace/setup. The scripts are
* `start_up_sequence.sh` starts all components and is called by crontab at reboot.
* `control_io.py` used by start_up_sequence to signal states.
* `use_correct_gateway.sh` is called in .bashrc to ensure that the default gateway is reset to 192.168.8.1 after an ethernet cable is connected. It is actually done when we log in through ssh.
* `wait_for_internet.sh` waits for internet connectivity by pinging google.

The files are available in the `/OES/pi_setup` folder.

The first line of crontab should look like this:
`@reboot /home/pi/workspace/setup/start_up_sequence.sh`