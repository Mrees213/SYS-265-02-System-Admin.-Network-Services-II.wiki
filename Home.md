The first thing I downloaded the compose.yaml from Git Hub and opening up in vs. code to update the version numbers. Next, I opened the compose.yaml file in Visual Studio Code to update the version numbers for the relevant services. This involved modifying the image tags to specify the latest compatible versions, ensuring that the dependencies aligned correctly.

After making the necessary updates, I saved the file and transferred it to the Docker host (docker01) using WinSCP (Windows Secure Copy Protocol). This was done by securely connecting to the remote server and copying the updated compose.yaml file into the appropriate directory where Docker Compose configurations are maintained.

Once the file was successfully uploaded, I accessed the Docker host (docker01) via Sputty  and navigated to the directory containing the updated compose.yaml file: To deploy and start the services defined in the compose.yaml file, I executed the following Docker Compose command:
docker compose -f elkstack.yaml up -d
Here, -f elkstack.yaml explicitly specifies the ELK Stack configuration file.
up initializes and starts all services defined in the YAML file.
-d runs the containers in detached mode, allowing them to operate in the background.
After ensuring that the services were running, I verified the status and the port bindings of the deployed containers by executing: docker ps. This command displayed a list of active containers along with their container IDs, images, status, and port mappings, confirming that the ELK Stack services were successfully launched and accessible. Google drive link: https://drive.google.com/file/d/1D1FfRRo8LDLkj8pMb5dKLzd5P1JYUNWS/view?usp=drive_link