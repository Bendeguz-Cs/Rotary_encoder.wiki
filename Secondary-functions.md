> [!IMPORTANT]
> This page is mainly for developers, find the core features on the [Home page](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki/Home)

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