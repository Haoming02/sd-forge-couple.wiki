For [API](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/API) usages, this Extension takes <b><ins>11</ins> + 6</b> parameters:

```js
enable: Boolean = true
disable_hr: Boolean = true | false
mode: String = "Basic" | "Advanced" | "Mask"
separator: String = "\n"
direction: String = "Horizontal" | "Vertical"
background: String = "None" | "First Line" | "Last Line"
background_weight: Number = 0.1 ~ 1.5
mapping: Array = Array[] | Object[]
common_parser: String = "off" | "{ }" | "< >"
common_debug: Boolean = true | false
def_in_prompt: Boolean = true | false
...
```

> The last **6** parameters are for **Tile** Mode, just pass in `null`

To use this Extension with API, add the following example object to the **`alwayson_scripts`** entry of your payload, and adjust the parameters as needed.

## Common Parameters

- **enable** is always `true` ~~*(otherwise why are you here)*~~
- **disable_hr** is always required *(`true` recommended)*
- **mode** is always required
- **separator** is always required
    - Pass an empty string (`""`) to use the newline character
- **common_parser**, **common_debug**, and **def_in_prompt** are always required

<br>

## Basic Mode

- **direction** is always required
- **background** is always required
- **background_weight** is required if **background** is not `"None"`; can be `null` otherwise
- **mapping** can just be `null`

<details>
<summary>example payload</summary>

```json
"forge couple": {
    "args": [
        true,
        true,
        "Basic",
        "",
        "Horizontal",
        "First Line",
        0.5,
        null,
        "{ }",
        false,
        true,
        null,
        null,
        null,
        null,
        null,
        null,
    ]
}
```

</details>

<br>

## Advanced Mode

- **direction** can just be `null`
- **background** can just be `null`
- **background_weight** can just be `null`
- **mapping** is an array of `float` arrays
    - Each `float` array corresponds to a region, with <b><ins>5</ins></b> values: **x1**, **x2**, **y1**, **y2**, and **weight**

<details>
<summary>example payload</summary>

```json
"forge couple": {
    "args": [
        true,
        true,
        "Advanced",
        "",
        null,
        null,
        null,
        [
            [
                0.0,
                0.5,
                0.0,
                1.0,
                1.0
            ],
            [
                0.5,
                1.0,
                0.0,
                1.0,
                1.0
            ]
        ],
        "{ }",
        false,
        true,
        null,
        null,
        null,
        null,
        null,
        null,
    ]
}
```

</details>

<br>

## Mask

- **direction** can just be `null`
- **background** is always required
- **background_weight** is required if **background** is not `"None"`; can be `null` otherwise
- **mapping** is an array of dictionary
    - Each dictionary corresponds to a region, with <b><ins>2</ins></b> key-value pairs: **mask** and **weight**
    - The **mask** is a grayscale image where white color is active, encoded in `base64`
        - Masks will be automatically resized to the generation size
    - The **weight** is a `float`

<details>
<summary>example payload</summary>

```json
"forge couple": {
    "args": [
        true,
        true,
        "Mask",
        "",
        null,
        "First Line",
        0.5,
        [
            {
                "mask": "<mask in base64>",
                "weight": 1.0
            },
            {
                "mask": "<mask in base64>",
                "weight": 1.0
            }
        ],
        "{ }",
        false,
        true,
        null,
        null,
        null,
        null,
        null,
        null,
    ]
}
```

</details>
