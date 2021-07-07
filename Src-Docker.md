# Docker
The docker dicretory contains everything related to docker.

# Files
All of the files in the `Docker` folder.
## DockerCompose.ts
`DockerCompose.ts` Contains the following.

## `Function` : [DockerCompose(dir: string)](https://github.com/Tolfix/dmcd/blob/fed2e0a804ef07a5f658bbdd73bd5497d314d5f2/src/Docker/DockerCompose.ts#L8)
This function runs `docker-compose up -d` on a `docker-compose.yml` file. <br/>
The parameter `dir` expects a string which should be the location where our `docker-compose.yml` is located at

---

## `Function` : [CreateDockerCompose(options: ICreateDockerCompose)](https://github.com/Tolfix/dmcd/blob/fed2e0a804ef07a5f658bbdd73bd5497d314d5f2/src/Docker/DockerCompose.ts#L25)
This functions creates a `docker-compose.yml` string which can be used to create the file. <br/>
The parameter `options` exepects [`ICreateDockerCompose`]() *coming soon*