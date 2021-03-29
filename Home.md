Welcome to the workout-log-api wiki!

Initial API contract proposal:
```
  {
    user_id: "number",
    workout_date: "date",
    interval: {
      number: "number",
      type: "minutes|seconds"
    },
    moviment: [{
      id: 1,
      qtde: "number",
      serie: "number",
    }],
    observacao: "string|null"
  }
```

Example of workout log
Data: 22/02/2021

Name: Romeu

Series  | Movimentos          | Intervalo

 3 x 15 | Flexões             | 3 minutos

 2 x 30 | Abdominais Remador  | 3 minutos

 3 x 10 | Pull Ups            | 3 minutos

Obs: ""
