# Code Questions

Solutions for coding challenges and small language-learning exercises (mostly Go and TypeScript), aiming to be cleaner than earlier solutions in [`pre-2020/LeetCode`](../pre-2020/LeetCode).

## Contents

| Directory | Description |
| :--- | :--- |
| [`AdventCode/`](./AdventCode) | Advent of Code solutions (2021–2023). |
| [`DatastructuresAndAlgorithms/`](./DatastructuresAndAlgorithms) | Data structure and algorithm practice. |
| [`Learning/`](./Learning) | Small experiments covering concurrency, fuzzing, generics, profiling, trees, and `make`. |
| [`Leetcode/`](./Leetcode) | LeetCode problem solutions. |
| [`Old/`](./Old) | Earlier solutions from 2022 and prior. |
| [`sample/`](./sample) | Starter templates used by the scaffolding script (`go`, `gof`, `mysql`, `ts`, `tsf`). |
| [`scripts/`](./scripts) | Helper script (`create-new.sh`) to scaffold a new problem folder. |

## Usage

### Create a new problem from a template

```bash
./scripts/create-new.sh -t go -n TwoSum
```

### Run TypeScript solutions

Requires Node/npm (`ts-node`, `typescript`, `@types/node`):

```bash
ts-node typescript.ts
```

### Run Go solutions

Requires Go:

```bash
go run go.go
```
