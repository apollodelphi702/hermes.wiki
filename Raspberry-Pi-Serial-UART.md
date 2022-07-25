# Prerequisites
It's recommended that you install `minicom` on your system - it's available from most system package managers under the name `minicom`.
On macOS, this can be done with:
```bash
$ brew install minicom
```

You'll also need:
- [USB-to-serial ('TTL') cable](https://thepihut.com/products/usb-to-ttl-serial-cable-debug-console-cable-for-raspberry-pi)

# Physically connecting the Pi
![Pinout diagram](https://user-images.githubusercontent.com/109349730/180669999-2ab26930-18ea-408d-abe0-3763bebf4617.png)
![Photo of connections](https://user-images.githubusercontent.com/109349730/180670611-b1539cd0-9e33-41ea-a0db-0ed77d776d34.png)


**:warning: Important! :warning:** All of the correct pins are along the outer edge of the Pi. Do not connect to any of the inner pins.

As shown on the pinout diagram, you should connect:
- 5V power (red) to pin 2 [**be very careful not to connect this to the 3v3 power line - pin 1**]
- Ground (black) to pin 6
- USB TX (green) to pin 8 (GPIO 14 / TXD)
- USB RX (white) to pin 10 (GPIO 15 / RXD)

Note that the coloring above is according to the USB-to-serial cable linked above. Some cables switch the colors of the TX and RX wires as the colors are relative to the device instead of the USB port as these ones are. (It won't cause any damage if the TX and RX wires are connected backwards but you naturally won't get any serial input/output).

# Configuring Minicom
1. Run `minicom -s` to start minicom and enter the configuration menu.

    ![minicom configuration menu](https://user-images.githubusercontent.com/109349730/180669665-e3ece06c-d6f1-4681-b7f6-27d5f99c521e.png)

2. Navigate down to 'Serial port setup' with the arrow keys and press <kbd>Enter</kbd>.

    ![image](https://user-images.githubusercontent.com/109349730/180669640-82a82662-132a-4741-8a92-35bc435b68b9.png)

    On this screen, ensure your settings are as shown.
    > **Your serial device name (option A) may vary.** This example is from macOS, on Linux the serial device will ordinarily be something like `/dev/ttyS0` or `/dev/ttyUSB0`.

    > ![Communication Parameters](https://user-images.githubusercontent.com/109349730/180669873-4cac294b-c178-4ceb-b6b9-0015d08e4733.png)
    > 
    > You will ordinarily have to change the baud rate to 115200, with 8-N-1 data-partity-stop bits. This can be done easily by selecting option E - **Bps/Par/Bits** and then pressing <kbd>E</kbd>, followed by <kbd>Q</kbd> and <kbd>Enter</kbd>.

    > You may also have to set **Hardware Flow Control** to No.

3. Close each of the menus by pressing <kbd>Enter</kbd> (including the settings menu at the prompt _'Change which setting?'_).

4. You can then select 'Save setup as dfl' (save as default) and select 'Exit from Minicom'

# Configuring Raspberry Pi OS
This is not required for use with Hermes but might be useful for testing your serial adapter.

1. Edit the boot config.txt to enable serial UART
    ```bash
    $ sudo nano /boot/config.txt
    ```
    Then add the following to the bottom of the file:
    ```bash
    # Enable serial UART
    enable_uart=1
    ```
    > If you want higher performance serial UART you can use the `miniuart-bt` device tree overlay to use the miniUART for
    > bluetooth and use the high performance UART for GPIO instead.
    >  
    > If you'd like to do this, also add the following line after the above:
    ```bash
    # Use miniUART for bluetooth instead
    dtoverlay=miniuart-bt
    ```
2. Reboot the system. You can use `sudo reboot`
3. Install Python PIP and the necessary PIP module
    ```bash
    $ sudo apt install python3-pip
    $ sudo python -m pip install pyserial
    ```
4. Add the following to a file (you can use nano with `nano serial_test.py`)
    ```python
    import serial

    # Start serial on /dev/serial0 with a baud rate of 115200 baud and a timeout of 3.
    serial_port = serial.Serial('/dev/serial0', 115200, timeout = 3)

    print("Listening...")
    while True:
        serial_port.write(b"\r\nEnter something: ")  # Write a prompt for input.
        recv = serial_port.read(10)     # Read up to 10 bytes.
        print(recv)                     # Print the received bytes.
        serial_port.write(b"\r\n> ")    # Write a prefix of a newline followed by '> '.
        serial_port.write(recv)         # Echo the received bytes back to the serial device.
    ```
5. Execute the script with `python serial_test.py`.
    - You should see an empty string every 3 seconds until you send a message at which point you will see
      the message that you entered on the other end.
6. If you get 'Permission denied', do the following:
    ```bash
    sudo adduser pi dialout
    ```
    (Where `pi` is your username).

# Testing
Having configured minicom as above, you can now just run `minicom` to start it with the settings already defined.

- You should immediately begin to see serial input in minicom after the USB-to-serial adapter is connected to your computer if your Pi is running Hermes.
- Alternatively, you can start a standard version of Raspberry Pi OS ([see above](#configuring-raspberry-pi-os)) and run a simple Python script to test UART support.