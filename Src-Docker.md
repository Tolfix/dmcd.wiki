# Docker
The docker dicretory contains everything related to docker.

# Files
All of the files in the `Docker` folder.
## [DockerCompose.ts](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerCompose.ts)
`DockerCompose.ts` contains the following.

## `Function` : [DockerCompose(dir: string)](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerCompose.ts#L8)
This function runs `docker-compose up -d` on a `docker-compose.yml` file. <br/>
The parameter `dir` expects a string which should be the location where our `docker-compose.yml` is located at

## `Function` : [CreateDockerCompose(options: ICreateDockerCompose)](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerCompose.ts#L25)
This functions creates a `docker-compose.yml` string which can be used to create the file. <br/>
The parameter `options` expects [`ICreateDockerCompose`]() *coming soon*

---

## [DockerDown.ts](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerDown.ts) 
`DockerDown.ts` contains the following.

## `Function` : [DockerRemove(dir: string)](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerDown.ts#L5)
This functions removes the container and it volumes. <br/>
The paremeter `dir` expects a directory where the `docker-compose.yml` file is located at. <br/>
It returns an `Boolean` if the deletion was succesful or not.