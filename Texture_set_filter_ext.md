## Description

Sets the [filtering mode](Texture_constants "wikilink") for the texture
bound to the first sampler stage, the better the quality the slower to
render.

## Parameters

| Parameter | Data Type | Description                                                           |
| --------- | --------- | --------------------------------------------------------------------- |
| stage     | int       | index of the sampler stage to change                                  |
| filter    | integer   | texture constant (tx_none, tx_nearest, tx_bilinear, tx_trilinear) |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates setting trilinear filtering
texture_set_filter_ext(0, tx_trilinear);
```

__NOTOC__