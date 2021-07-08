# Docker
The docker dicretory contains everything related to docker.

## [DockerCompose.ts](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerCompose.ts)
`DockerCompose.ts` contains the following.

## `Function` : [DockerCompose(dir: string)](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerCompose.ts#L8)
**Paremeters**
* `dir` : Expects a string which should be the location where our `docker-compose.yml` is located at.

**Returns**: `Promise<String>` <br/>
**Description**: This function runs `docker-compose up -d` on a `docker-compose.yml` file.

## `Function` : [CreateDockerCompose(options: ICreateDockerCompose)](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerCompose.ts#L25)
**Paremeters**
* `options` : Expects [`ICreateDockerCompose`](https://github.com/Tolfix/dmcd/wiki/Src-Interfaces#interface--icreatedockercompose).

**Returns**: `String` <br/>
**Description**: This functions creates a `docker-compose.yml` string which can be used to create the file.

---

## [DockerDown.ts](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerDown.ts) 
`DockerDown.ts` contains the following.

## `Function` : [DockerRemove(dir: string)](https://github.com/Tolfix/dmcd/blob/master/src/Docker/DockerDown.ts#L5)
**Paremeters**
* `dir` : Expects a directory where the `docker-compose.yml` file is located at

**Returns**: `Boolean` <br/>
**Description**: This functions removes the container and it volumes.

---

## [Pull.ts](https://github.com/Tolfix/dmcd/blob/master/src/Docker/Pull.ts)
`Pull.ts` contains the following.

## `Function` : [PullImage(dir: string)](https://github.com/Tolfix/dmcd/blob/master/src/Docker/Pull.ts#L5)
**Paremeters**
* `dir` : The location where `docker-compose.yml` is located at.

**Returns**: `Boolean` <br />
**Description**: This functions pulls the image of the service the `docker-compose.yml` contains.
