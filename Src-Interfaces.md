# Interfaces
The interface directory contains everything related to interfaces.
Every interface starts with **I**.

## [CD.ts](https://github.com/Tolfix/dmcd/blob/master/src/Interfaces/CD.ts)
`CD.ts` contains the following.

## `Interface` : [ICD](https://github.com/Tolfix/dmcd/blob/master/src/Interfaces/CD.ts#L4)
Structure
```ts
export interface ICD
{
    name: string;
    image: string;
    env?: Array<ENV>;
    ports?: Array<PORTS>;
    webhookUrl: string;
    status: string;
    restartPolicy: "always" | "never" | "on_failure" | "unless_stopped";
}
```

---

## `Interface` : [ENV](https://github.com/Tolfix/dmcd/blob/master/src/Interfaces/CD.ts#L15)
Structure
```ts
export interface ENV
{
    value: string;
    name: string;
}
```

---

## `Interface` : [PORTS](https://github.com/Tolfix/dmcd/blob/master/src/Interfaces/CD.ts#L21)
Structure
```ts
export interface PORTS
{
    host: string;
    container: string;
}
```

## [Docker.ts](https://github.com/Tolfix/dmcd/blob/master/src/Interfaces/Docker.ts)
`Docker.ts` contains the following.

## `Interface` : [ICreateDockerCompose](https://github.com/Tolfix/dmcd/blob/master/src/Interfaces/Docker.ts#L3)
Structure
```ts
export interface ICreateDockerCompose
{
    name: string;
    image: string;
    restartPolicy: "always" | "never" | "on_failure" | "unless_stopped";
    env?: ENV[];
    ports?: PORTS[];
}
```
