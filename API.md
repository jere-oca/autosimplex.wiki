Para interactuar directamente con la API, utilizar [`curl`](https://curl.se/) o una aplicación para testear APIs.

>Correr la aplicación en `autosimplex/backend/` o contenedor `go_backend`.

El endpoint será http://localhost:8080/process, al cual se debe enviar una solicitud JSON que comprenda:

- Función objetivo a maximizar
- Cantidad y de variables de decisión
- Cantidad y restricciones

Ejemplo en `curl`:

```bash
curl -X POST http://localhost:8080/process \
-H "Content-Type: application/json" \
-d '{
  "objective": {
    "n": 4,
    "coefficients": [3.2, 0.75, 5, 7.8]
  },
  "constraints": {
    "rows": 4,
    "cols": 5,
    "vars": [1, 1.5, 2, 3, 4,
    0, 1, 2.5, 6.3, 8,
    0, 1, 1, 0.8, 7,
    1, 5, 2.1, 3, 13]
  }
}'
```

El servidor devolverá el JSON correspondiente a la respuesta (o advertencia en caso de que no exista una única solución óptima) y los pasos realizados:

```json
{
  "optimal_value": 12.8,
  "solution": [
    4,
    0,
    0,
    0
  ],
  "steps": [
    {
      "iteration": 0,
      "base_variables": [
        5,
        6,
        7,
        8
      ],
      "non_base_variables": [
        1,
        2,
        3,
        4
      ],
      "reduced_costs": [
        0,
        0,
        0,
        0
      ],
      "b_vector": [
        4,
        8,
        7,
        13
      ],
      "entering_var": 4,
      "leaving_var": 6,
      "t_value": 1.2698412698412698
    },
    {
      "iteration": 1,
      "base_variables": [
        5,
        4,
        7,
        8
      ],
      "non_base_variables": [
        1,
        2,
        3,
        6
      ],
      "reduced_costs": [
        0,
        1.238095238095238,
        3.095238095238095,
        1.238095238095238
      ],
      "b_vector": [
        0.1904761904761907,
        1.2698412698412698,
        5.984126984126984,
        9.19047619047619
      ],
      "entering_var": 1,
      "leaving_var": 5,
      "t_value": 0.1904761904761907
    },
    {
      "iteration": 2,
      "base_variables": [
        1,
        4,
        7,
        8
      ],
      "non_base_variables": [
        2,
        3,
        5,
        6
      ],
      "reduced_costs": [
        4.514285714285715,
        5.685714285714285,
        3.2,
        -0.285714285714286
      ],
      "b_vector": [
        0.1904761904761907,
        1.2698412698412698,
        5.984126984126984,
        9
      ],
      "entering_var": 6,
      "leaving_var": 4,
      "t_value": 8
    }
  ]
}
```
