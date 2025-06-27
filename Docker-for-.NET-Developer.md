> [!CAUTION]
> We need to structure the blog in such a manner that it contains all these details in an easy and understandable manner.
> - <strike>First explain why do we need Linux installed using WSL 2 on Windows, then explain how to install it</strike>
> - <strike>Then explain how to navigate to the source code folder using the Linux shell</strike>
> - <strike>Then explain Docker commands in detail</strike>
> - <strike>Then explain how to build the image from the published code</strike>.
> - <strike>Then explain how does the released ASP.NET Core code is deployed in the Docker containers</strike>.
> - <strike>And which container port to map to the port of the host machine</strike>.
> - How to find which port of the container is being used by the application? Provide links to the official documentation.
> - Also describe the issues that we encountered while doing deploying the application and how to resolve them. How to use `docker logs <container_id>` to look for any mishaps during the start of the container from the image.
> - Explain what are multi-stage builds, why should we care about them? What are the best practices to follow for multi-stage builds.

## 1. Docker
### 1.1 Concepts & workshop
This section contains the links to the official Docker documentation.
- The basics
  - [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
  - [What is an image?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/)
  - [What is a registry?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-registry/)
  - [What is Docker Compose?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-docker-compose/)
- Building images
  - [Understanding the image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)
  - [Writing a Dockerfile](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/)
  - [Build, tag, and publish and image](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/)
  - [Using the build cache](https://docs.docker.com/get-started/docker-concepts/building-images/using-the-build-cache/)
  - [Multi-stage builds](https://docs.docker.com/get-started/docker-concepts/building-images/multi-stage-builds/)
- Running containers
  - [Publishing and exposing ports](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)
  - [Overriding container defaults](https://docs.docker.com/get-started/docker-concepts/running-containers/overriding-container-defaults/)
  - [Persisting container data](https://docs.docker.com/get-started/docker-concepts/running-containers/persisting-container-data/)
  - [Sharing local files with containers](https://docs.docker.com/get-started/docker-concepts/running-containers/sharing-local-files/)
  - [Multi-container applications](https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/)
- Workshop
  - [Part 1: Containerize an application](https://docs.docker.com/get-started/workshop/02_our_app/)
  - [Part 2: Update the application](https://docs.docker.com/get-started/workshop/03_updating_app/)
  - [Part 3: Share the application](https://docs.docker.com/get-started/workshop/04_sharing_app/)
  - [Part 4: Persist the DB](https://docs.docker.com/get-started/workshop/05_persisting_data/)
  - [Part 5: Use bind mounts](https://docs.docker.com/get-started/workshop/06_bind_mounts/)
  - [Part 6: Multi-container apps](https://docs.docker.com/get-started/workshop/07_multi_container/)
  - [Part 7: Use Docker Compose](https://docs.docker.com/get-started/workshop/08_using_compose/)
  - [Part 8: Image-building best practices](https://docs.docker.com/get-started/workshop/09_image_best/)
  - [Part 9: What next](https://docs.docker.com/get-started/workshop/10_what_next/)

### 1.2 Why we need Linux to install Docker
The Docker CLI (command line) needs a background service called the Docker daemon (`dockerd`) to work. This daemon needs Linux kernel for its features like `namespaces` and `cgroups`. Windows doesn't have these natively, so using the WSL (Windows Subsystem for Linux) bridges the gap by adding a lightweight Linux kernel to Windows. This lets us install Docker Engine (CLI + Daemon) directly in a Linux environment (Ubuntu, in our case) on our Windows machine.

We will go through [How to install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install) blog post to install Linux on Windows.

### 1.3 Install Docker
We will go through [Install Docker in WSL 2 without Docker Desktop](https://nickjanetakis.com/blog/install-docker-in-wsl-2-without-docker-desktop) to install Docker in WSL.
In case if this is the first time we are installing Docker on our machine, start with Step 2. In case if our machine is using Docker Desktop go through the entire post.

### 1.4 Navigate file on Windows via Linux shell
We can access `C:` drive of our Windows machine via Linux shell, as follows:
```shell
username@PC_name:~$ cd /mnt/c
```

Upon hitting enter we will enter the `C:` drive.
```shell
username@PC_name:/mnt/c$ 
```

Now, we can type the `ls` command to view the contents of our `C:` drive. For more details read [this answer](https://askubuntu.com/questions/1380253/where-is-wsl-located-on-my-computer#answer-1380274) on StackExchange.

### 1.5 Commands
| Command | Description |
| --- | --- |
| `docker run -d -p 8080:80 docker/welcome-to-docker` | Creates and starts a new container from the specified image in detached mode |
| `docker ps`                                         | Lists all running containers |
| `docker ps -a`                                      | Lists all containers both running and stopped |
| `docker stop <the-container-id>`                    | Stops the container with the specified UUID |
| `docker search <image_name>`                        | Searches specified image on Docker Hub |
| `docker pull <image_name>`                          | Pulls the image |
| `docker image ls`                                   | Lists the Docker images currently available on our system |

> [!NOTE]
> - `docker run -d -p 8080:80 docker/welcome-to-docker` does the following
>   - `docker run` instructs Docker to create and start a new container from the specified image (`docker/welcome-to-docker` in our case).
>   - `-d` flag runs the container in detached mode, meaning it operates in the background rather than keeping the terminal session tied to the container's output.
>   - `-p 8080:80` flag configures port mapping, binding port `8080` on the host machine to port 80 inside the container. This allows external traffic directed to the host's port 8080 to be forwarded to port `80` of the container, where the application (likely a web server) is listening.
>   - `docker/welcome-to-docker` part specifies the Docker image used to create the container. Here `docker` is the repository name and `welcome-to-docker` is the image name.
>   - the output from this command is the full container ID: `191e4922924082483092d320cb960e5f7160be0d8611d9e23e35e2a198cc5f97`.
> - While using `docker stop <the-container-id>` command, we don't need to provide the full ID, we only need to provide enough of the ID to make it unique. Since there is only one container running, it can be stopped using the `docker stop 1` command. Because at this point, using `1` is enough to uniquely identify the container.
> - When `docker pull <image_name>` is executed, we will see multiple lines with the following format: `<Short UUID>: Download Complete`, each line represents a different downloaded layer of the image. Remember that each layer is a set of filesystem changes and provides functionality of the image.
> - `docker image ls` command lists Docker images currently available on our system. The `welcome-to-docker` image has a total size of approximately 18.6MB. The image size represented here reflects the uncompressed size of the image, not the downloaded size of the layers.

## 2. ASP.NET Core Web API
### 2.1 Create `Hello Docker` web API app
We will create an ASP.NET Core web API application and remove all the existing APIs and create the following controller class:
```csharp
namespace Hello.Docker.Controllers;
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("hello")]
public class HelloController : ControllerBase
{
  [HttpGet]
  public ObjectResult GetHelloDocker() => Ok("Hello Docker!");
}
```

Execute the application in the Visual Studio and hit the `https://localhost:<port_number>/hello` URL to see if it returns `Hello Docker!`.

> [!IMPORTANT]
> I named the project `Hello.Docker` thus the resulting name of the project file is `Hello.Docker.csproj`. It is important because when we publish (using `dotnet publish` command) this project, a `Hello.Docker.dll` will be generated, along with other files and folders, which will be used as the entry point in Dockerfile.

### 2.2 Publish app via CLI
In case you want to read in detail, browse the blog post: [Run an ASP.NET Core app in Docker containers](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-9.0) on MSDN.

We will build and run manually (on our Windows machine and not WSL).
- Open _Powershell_ or _CMD_ and navigate to the folder which contains the project (`Hello.Docker.csproj` file).
- Run the [dotnet publish](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) command:
  ```bat
  dotnet publish -c Release -o published
  ```
  The command arguments:
    - Build the app in release mode (the default is debug mode).
    - Create the assets in the _published_ folder.
- Run the app
  ```bat
  dotnet published\Hello.Docker.dll
  ```
- We will see a separate shell open up with the following info on it:
  ```bat
  info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:<port_number>
  info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
  info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
  info: Microsoft.Hosting.Lifetime[0]
      Content root path: <your_drive_name>k:\hello-docker\Hello.Docker
  ```
  Now, we can type the URL: `http://localhost:<port_number>/hello` in the browser and hit it to see the response: **Hello Docker!**.

### 2.3 Create Dockerfile
> [!IMPORTANT]
> Dockerfile has no extension, just the name.

In our app's Solution Explorer in the Visual Studio, we will right-click the project (`Hello.Docker`) and click on `Add -> New Item` and type the name Dockerfile, without any extension, only the name and paste the following:
```Containerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY published/ ./
ENTRYPOINT ["dotnet", "Hello.Docker.dll"]
```

## 3. Deploying the app in the Docker container
1. Open Ubuntu shell, by pressing `Win` button and typing _Ubuntu_.
2. Navigate to the folder which contains our project file—`Hello.Docker.csproj`, see section [1.4](https://github.com/phougatv/phougatv/wiki/Docker-for-.NET-Developer/#14-access-file-on-windows-via-linux-shell).
3. `docker build -t <image_name> .` (don't miss the `.` after image name) to build the image.
4. `docker run -d -p 5000:8080 <image_name>` to run the container.
5. `docker ps` list all the running containers. If it contains the details of our container, means our app code is successfully deployed in the Docker container.
6. `docker logs <container_id>` to see the logs within the container, here we will see the port number (most likely `8080`) on which our app is listening.
7. But in point 4, we have mapped `8080` port of the container with the `5000` port of the host machine (our laptop/desktop). So, type `http://localhost:5000/hello` in the browser and we will see the response `Hello Docker!`.

### 3.1 Likely issues
#### Issue 1 — Version mismatch
If the application is targeting `.NET 8.0`, and Dockerfile expects `.NET 9.0` as per `FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime`, the container will immediately exit, with `Exit Code 150`, as soon as it starts, because of _invalid or missing dependencies_ in the `published` folder. In this case the dependency is `.NET 8.0` which is missing.

[Default ASP.NET Core port changed from 80 to 8080](https://learn.microsoft.com/en-us/dotnet/core/compatibility/containers/8.0/aspnet-port)

## 4. Learn more
- [WSL 2 where is Docker volume location?](https://github.com/microsoft/WSL/discussions/4176)
- [Where Docker image is stored with Docker Desktop for Windows?](https://stackoverflow.com/questions/62380124/where-docker-image-is-stored-with-docker-desktop-for-windows)
- [How to set up Docker within Windows System for Linux (WSL 2) on Windows 10](https://www.hanselman.com/blog/how-to-set-up-docker-within-windows-system-for-linux-wsl2-on-windows-10)
- [Announcing .NET Chiseled Containers](https://devblogs.microsoft.com/dotnet/announcing-dotnet-chiseled-containers/)
  - 📺 [Chiselled Ubuntu Containers](https://www.youtube.com/watch?v=o8NILnbjhQ4)
  - 📺 [.NET Containers advancements in .NET 8 | .NET Conf 2023](https://www.youtube.com/watch?v=scIAwLrruMY)
  - 📺 [.NET in Ubuntu and Chiseled Containers — Canonical & Microsoft](https://www.youtube.com/watch?v=pnsYc8GskCw)
  - [Container workshop](https://github.com/richlander/container-workshop)