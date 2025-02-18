For [API](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/API) usages, this Extension takes <b><ins>10</ins></b> parameters:

```js
enable: Boolean = true
disable_hr: Boolean = true | false
mode: String = "Basic" | "Advanced" | "Mask"
separator: String = "..."
direction: String = "Horizontal" | "Vertical" | null
background: String = "None" | "First Line" | "Last Line" | null
background_weight: Number = 0.1 ~ 1.5 | null
mapping: Array = Array[] | Object[] | null
common_parser: String = "off" | "{ }" | "< >" | null
common_debug: Boolean = true | false | null
```

To use this Extension with API, add the following example object to the **`alwayson_scripts`** entry of your payload, and adjust the parameters as needed.

## Common Parameters

- **enable** is always `true` ~~*(otherwise why are you here)*~~
- **disable_hr** is always required *(`true` recommended)*
- **mode** is always required
- **separator** is always required
    - Pass an empty string (`""`) to use the newline character
- **common_parser** and **common_debug** can be ignored at the same time *(**ie.** only pass <b><ins>8</ins></b> parameters)* to use the default values *(`"{ }"`, `false`)*

<br>

## Basic Mode

- **direction** is always required
- **background** is always required
- **background_weight** is required if **background** is not `"None"`; can just be `null` otherwise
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
        "None",
        null,
        null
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
        ]
    ]
}
```

</details>

<br>

## Mask

- **direction** can just be `null`
- **background** is always required
- **background_weight** is required if **background** is not `"None"`; can just be `null` otherwise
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
        ]
    ]
}
```

</details>
