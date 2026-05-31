You can find the retired functions [here](https://www.github.com/Bendeguz-Cs/Rotary_encoder/wiki/DEPRECATED).

# Functions
 - [`Encoder encoder()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoder-encoder)

 - [`Encoder.begin()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoderbegin)

 - [`Encoder.read()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoderread)

 - [`Encoder.setLimits()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodersetlimits)

 - [`Encoder.setPosition()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodersetposition)

 - [`Encoder.setDirection()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodersetdirection)

 - [`Encoder.getDirection()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodergetdirection)

 - [`Encoder.scale()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoderscale)

 - [`Encoder.motion()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodermotion)

 - [`Encoder.lastMotionSince()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoderlastmotionsince)

 - [`Encoder.setDebounceTime()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encodersetdebouncetime)

 - [`Encoder.LEDRing()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoderledring)

 - [`Encoder.updatePattern()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoderupdatepattern)

---

**[Pattern functions](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki/LED-patterns)**

## Encoder encoder()
### Description
Sets up the pins.
If the value goes up for the wrong direction of rotation then flip the pins:

```c++
//value goes up for CW
Encoder encoder(4, 5);
```

```c++
//value goes up for CCW
Encoder encoder(5, 4);
```

### Parameters
 - `CLK_pin` - CLK pin of the encoder

 - `DT_pin` - DT pin of the encoder

### Example
```c++
//Set the pins of the encoder
Encoder encoder(4, 5);
```

## Encoder.begin()
### Description
Initializes the library.

### Parameters
 - none

### Example
```c++
//initialize the library
encoder.begin();
```

## Encoder.read()
### Description
Returns an `long` integer that can be changed by the rotary encoder. If the NeoPixel ring functionality is being used and the board runs an OS in the background, like freeRTOS on the ESP-32, it also updates the ring pattern currently displayed.

### Parameters
 - none

### Example
```c++
//Returns the value
encoder.read();
```

## Encoder.setLimits()
### Description
Returns an integer that can be changed by the rotary encoder but can be given a lower and an upper limit.

### Parameters
 - `long Minval` - lower stop

 - `long Maxval` - upper stop

### Example
```c++
//Constrains the encoder output value between 0 and 10
//affects the read() function
encoder.setLimits(0, 10);
```

## Encoder.setPosition()
### Description
Sets the value of the encoder to the `pos` parameter and returns `HIGH` if successful else it returns `LOW`.

### Parameters
 - `int pos` - the position to set the encoder value to

### Example
```c++
//sets the position of the encoder to zero
encoder.setPosition(0);
```

```c++
//if succesful at setting the value to zero it will print "1"
Serial.println(encoder.setPosition(0));
```

## Encoder.setDirection()
### Description
Sets the direction of the encoder used for incrementing/decrementing the output.

### Parameters
 - `bool direction` - can flip the direction of the encoder from the software side. Default value is `false`.

### Example
```c++
//flips the input direction
encoder.setDirection(true);
```

```c++
//flips input direction back
encoder.setDirection(false);
```

## Encoder.getDirection()
 >[!IMPORTANT]
 > This function hasn't been released yet
### Description
returns the current software direction of the encoder instance.

### Parameters
none

### Example

```c++
//print the current software direction
Serial.println(encoder.getDirection());
```

```c++
//flips encoder software direction
encoder.setDirection(!encoder.getDirection());
```

## Encoder.scale()
### Description
Sets increments of the output

### Parameters
 - `int scale` - the amount the `position` changes per click

### Example
```c++
//sets the scaling to 10
encoder.scale(10);
```

## Encoder.motion()
### Description
Returns `true` when the encoder was moved and keeps its value until it gets called, after that it goes back to `false`

### Parameters
 - none

### Example
```c++
//checks for motion
if(encoder.motion()) {  //only print the value of the encoder if it was moved
  Serial.println(encoder.read());
}
```

## Encoder.lastMotionSince()
### Description
returns `true` if the encoder has not had any motion for more than the amount of time you set.

### Parameters
 - `int noMotionTime` - the time of no motion required to return true

### Example
```c++
//sets the position of the encoder to zero
encoder.setPosition(0);
```

```c++
//if succesful at setting the value to zero it will print "1"
Serial.println(encoder.setPosition(0));
```

## Encoder.setDebounceTime()
### Description
Sets the time waiting between checking the encoder's pins

### Parameters
 - `int debounce_time`

### Example
```c++
//sets the debounce time to 2 milliseconds
encoder.setDebounceTime(2)
}
```

## Encoder.LEDRing()
### Description
Initializes the NeoPixel ring.

### Parameters
 - `int ledPin`
 - `uint16_t ledCount`

### Example
```c++
//initialize the ring
encoder.LEDRing(3, 20);  //init on pin 3 with 20 LEDs in total
```

## Encoder.updatePattern()
### Description
updates the pattern displayed on the NeoPixel ring. This function is only needed for boards running an OS like the ESP-32 with freeRTOS. for all other bare-metal boards this is managed automatically.

### Parameters
 - none

### Example
```c++
//update the pattern
encoder.updatePattern();
```

# Hardware

For testing and development of this library I'm using my custom board manufactured by [PCBWay](https://www.pcbway.com)

You can find and download all design and manufacturing files + schematics [here](https://www.pcbway.com/project/shareproject/Rotary_encoder_w_LED_ring_6f54efc7.html).

Special thanks to PCBWay for sponsoring the production of the prototype boards used in this project.
Make sure to check out their services at [www.pcbway.com](https://www.pcbway.com).

<img width="169" height="51" alt="image" src="https://github.com/user-attachments/assets/cadc9b50-77c6-4b7f-9263-1af4391e1b8d" />