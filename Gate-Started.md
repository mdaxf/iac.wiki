IAC Application Server: Installation and Build Guide

The IAC is the application server which supplies the core features of the iacf solution. This guide will walk you through the various methods of deploying and building the IAC applciation server, ensuring a seamless integration with your existing iacf ecosystem.

Option 1: Deploy the Pre-built Docker Image

For a quick and hassle-free deployment, you can leverage the pre-built Docker image available on Docker Hub. This option is ideal for environments where you have Docker installed and running, and you don't need to make any modifications to the iac application server codebase.

Pull the pre-built Docker image from Docker Hub:
docker pull iacf/iac-appserver:latest

Run the Docker container, mapping the desired host port to the container's port (default is 8080):

docker run -d -p 8000:8000 iacf/iac-appserver:latest

Please note that the iac application server is a backend server which will connect to the required databases (MySQL and MongoDB). The mysql and mongodb container and dump file can be run through the docker container as well. 

Option 2: Build from Source
If you need to customize the iac application server or integrate it with your existing Go-based applications, you can build it from source. This approach requires you to have Go (version 1.21 or higher) installed on your system.

Clone the iac repository from GitHub:

git clone https://github.com/mdaxf/iac.git

Navigate to the project directory:

cd iac

Build the iac application server:

go build

This command will produce an executable file (iac or iac.exe on Windows) that you can run directly on your system.

Option 3: Build Docker Image from Source

If you prefer to run the iac application server as a Docker container but want to build the image yourself, you can use the provided Dockerfile.

Clone the iac repository from GitHub:
git clone https://github.com/mdaxf/iac.git

Navigate to the project directory:

cd iac

Build the Docker image:

docker build -t iac-appserver:latest .

Run the Docker container, mapping the desired host port to the container's port (default is 8000):

docker run -d -p 8080:8080 iac-webserver:latest

Option 4: Build with Docker Compose

For a more comprehensive deployment that includes the IaC-UI web server and other required components (e.g., IaC backend server, databases), you can leverage Docker Compose. This approach ensures a consistent and reproducible deployment across different environments.

Clone the iacf repository from GitHub:

git clone https://github.com/mdaxf/iacf.git

Navigate to the repository directory:

cd iacf

Build and run the Docker containers using Docker Compose:

docker-compose up -d

This command will build and start the necessary containers, including the iac application server, iac application server, and required databases, based on the configurations defined in the docker-compose.yaml file.

Regardless of the deployment method you choose, make sure to refer to the IACF documentation for detailed configuration instructions, including setting up the required database connections and any other necessary integrations.

By following this guide, you'll be able to seamlessly deploy and build the iac application server, enabling a user-friendly interface for managing your infrastructure as code solution.