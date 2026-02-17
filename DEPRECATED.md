> [!IMPORTANT]
> These functions are no longer supported and will not be included in future updates

# Functions

`getMotion()`

`getDirection()`

## Encoder.getMotion()
### Description
Returns `true` if the encoder is moving, if t's not then it will return `false`

### Parameters
none

### Example
```c++
//prints a 1 to the serial monitor if the encoder is moving, else it prints 0
Serial.println(encoder.getMotion());
```

> [!NOTE]
> This function was removed in version [`2.0.0`](https://github.com/Bendeguz-Cs/Rotary_encoder/tree/v2.0.0)

> [!NOTE]
> This function is available in a similar way as [`encoder.motion()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodermotion)

## Encoder.getDirection()
### Description
Returns `1` for CW rotation, `-1` for CCW rotation

### Parameters
none

### Example
```c++
//
Serial.println(encoder.getDirection());
```

> [!NOTE]
> This function was removed in version [`2.0.0`](https://github.com/Bendeguz-Cs/Rotary_encoder/tree/v2.0.0)

> [!NOTE]
> This function is being reintroduced under the same name in [`2.5.0`](https://github.com/Bendeguz-Cs/Rotary_encoder/tree/v2.5.0)
> You can access the documentation [here](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodergetdirection)