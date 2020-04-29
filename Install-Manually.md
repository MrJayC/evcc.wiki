EVCC is provided as a binary executable file for the following operation system and CPU architectures:

- Linux 64-Bit (AMD and Intel CPUs)
- Linux 32-Bit (ARM 32-Bit CPUs, also runs on ARM 64-Bit CPUs)
- macOS 64-Bit (Intel CPUs)

Follow these steps to download the latest version:

- Open the releases page at [https://github.com/andig/evcc/releases](https://github.com/andig/evcc/releases)
- Under the latest version in the Assets section, download the `evcc_...` file for your operation system and CPU.
- Extract the files from the downloaded archive
  - macOS: double-click on the file
  - Linux: `tar -zxvf evcc_..._tar.gz`
- You will now have a folder containing the `evcc` binary, a LICENSE file and a README.md
- Copy the file to the computer you wish to run EVCC from
- Execute `evcc -h` to check that it runs properly and get the help output
- Now you are ready to configure your setup, for that continue to [Configure Manually](Configure-Manually) documentation
- Once the configuration is done, open your web browser at [http://127.0.0.1:7070/](http://127.0.0.1:7070/)

  **Note:** Replace `127.0.0.1` with the IP of the computer if it is not identical to the one where you run the browser)

### Setup Autostart on Linux

After configuration is done and testing is successful, you may want to make EVCC run automatically on your chosen computer. Follow these steps to setup EVCC as a system service that automatically starts when launching the computer and automatically restarts in case of a failure. This documentation is assuming your linux distribution supports `systemd`.

- Log in to your Linux computer
- Open an editor and create the service definition file:

  ```sh
  sudo nano /etc/systemd/system/evcc.service
  ```

- Copy the following content into the file

  ```
  [Unit]
  Description=evcc
  After=syslog.target
  [Service]
  ExecStart=/usr/local/bin/evcc --log error
  Restart=always
  [Install]
  WantedBy=multi-user.target
  ```

  Adjust the path to your `evcc` binary in `ExecStart` or copy the binary into the `/usr/local/bin` folder
- Test the service:

  ```sh
  sudo systemctl daemon-reload
  sudo systemctl start evcc
  sudo systemctl status evcc
  ```

  The output should contain `Active: active (running)` on success.
- Configure EVCC to start at boot:

  ```sh
  sudo systemctl enable evcc.service
  ```

- Done :)
