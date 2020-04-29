EVCC can also be installed with a Docker image.

**Note:** Currently the Docker image only supports AMD64 CPU architectures. It is planned to get support for ARM CPUs added as soon as possible.

Follow these steps to install the latest version:

- Log in to your computer running Docker
- Create a local directory where you want to EVCC configuration file to be
- Change to previously created directory
- Execute the following command:

  ```sh
  docker run -v $(pwd)/evcc.yaml:/etc/evcc.yaml -p 7070:7070 andig/evcc -h
  ```

  **Note:** On a Linux you might need to add `sudo` before the command!

  This installs a Docker container for EVCC and runs it once to show the command options
- Now you are ready to configure your setup, for that continue to [Configure Manually](Configure-Manually) documentation
- Once the configuration is done, start the container again by using the following command:

  ```sh
  docker run -v $(pwd)/evcc.yaml:/etc/evcc.yaml -p 7070:7070 andig/evcc
  ```

  **Note:** On a Linux you might need to add `sudo` before the command!

- Now open your web browser at [http://127.0.0.1:7070/](http://127.0.0.1:7070/)

  **Note:** Replace `127.0.0.1` with the IP of the computer if it is not identical to the one where you run the browser)
