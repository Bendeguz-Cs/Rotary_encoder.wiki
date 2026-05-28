Here are all the pattern functions for the LED ring with examples and images.
To use the patterns, simply call the start functions once and the LEDs will keep updating until you call an other function or [`noPattern()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki/LED-patterns#nopattern).

 > [!NOTE]
 > Make sure you have first [initialized the LED ring](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki#encoderledring).

# Patterns

 - [`positionDotPattern()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki/LED-patterns#positiondotpattern)

 - [`fillBarPattern()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki/LED-patterns#fillbarpattern)

 - [`gradientBarPattern()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki/LED-patterns#gradientbarpattern)

 - [`fixedGradientBarPattern()`](https://github.com/Bendeguz-Cs/Rotary_encoder/wiki/LED-patterns#fixedgradientbarpattern)

## `positionDotPattern()`

### Parameters
 - `byte red`
 - `byte green`
 - `byte blue`

### Usage
```c++
encoder.positionDotPattern(25, 25, 25); //start the dot pattern with a white, approx. 10% bright dot
```

### Preview

coming soon

## `fillBarPattern()`

### Parameters
 - `byte red`
 - `byte green`
 - `byte blue`

### Usage
```c++
encoder.fillBarPattern(25, 25, 25); //start the bar pattern which will be filled from the first pixel
```

### Preview

coming soon