Welcome to the wiki for the **<ins>Forge Couple</ins>** extension!

## Basic Usage
**W.I.P**

## Advanced Usage
**W.I.P**

## API
For [API](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/API) usages, this Extension takes **<ins>7</ins>** parameters:

```js
enable: Boolean = true
mode: String = "Basic" | "Advanced" | "Mask"
separator: String = ""
direction: String = "Horizontal" | "Vertical" | null
background: String = "None" | "First Line" | "Last Line" | null
background_weight: Number = 0.1 ~ 1.0 | null
mapping: Array = list[list] | list[dict] | null
```

> To use the Extension with API, add the following example object to the **`alwayson_scripts`** entry of your payload

### Examples

- **Basic**:

Usage is basically the same as on the Webui
- **direction** is required
- If **background** is not set to `"None"`, then **background_weight** is also required
- **mapping** can just be `null`

<details>
<summary>payload</summary>

```json
"forge couple": {
    "args": [
        true,
        "Basic",
        "\n",
        "Horizontal",
        "None",
        null,
        null
    ]
}
```

</details>

- **Advanced**:

Usage is basically the same as on the Webui
- **direction**, **background**, **background_weight** can just be `null`
- **mapping** is an array of array. Each array corresponds to a region, with 3 values: **x**, **y**, **weight**. The rules for the values are the same.

<details>
<summary>payload</summary>

```json
"forge couple": {
    "args": [
        true,
        "Advanced",
        "\n",
        null,
        null,
        null,
        [
            [
                "0.00:0.50",
                "0.00:1.00",
                "1.0"
            ],
            [
                "0.50:1.00",
                "0.00:1.00",
                "1.0"
            ]
        ]
    ]
}
```

</details>

- **Mask**:

This is an API-only mode
- **direction** can just be `null`
- If **background** is not set to `"None"`, then **background_weight** is also required
- **mapping** is an array of dictionary. Each dictionary corresponds to a region, with 2 values: **mask**, **weight**. The mask is a grayscale image, with white color meaning active while black color meaning inactive, encoded in base64.

<details>
<summary>payload</summary>

```json
"forge couple": {
    "args": [
        true,
        "Mask",
        "\n",
        null,
        "None",
        null,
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

## Showcase
**W.I.P**

<p align="center">
<img src="img/10.jpg" height=384>
</p>

```
a cinematic photo of a couple, from side, outdoors
couple photo, man, black tuxedo
couple photo, woman, white dress
wedding photo, holding flower bouquet together
sunset, golden hour, lens flare
```
