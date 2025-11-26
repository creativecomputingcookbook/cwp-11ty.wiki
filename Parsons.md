We use [js-parsons](https://js-parsons.github.io/). There is no documentation, but examples on that website could also be helpful. Do note that our implementation has been **modified** to allow extra features, but most of it should be backwards compatible. See [here](https://github.com/creativecomputingcookbook/cwp-11ty/blob/77d6835f9c1ccaedae531b40da6d801edb880961/src/parsons-test.md?plain=1) for some examples.

There are no immovable blocks yet.

The default setting in the pages requires users to also drag the code to the correct indentation. This can be debated.

## Modifications

### Multi-line blocks

Suffixing a line with `#continue` allows the creation of multi-line blocks. For example,
```
line 1 #continue
line 2
line 3
```
would result in lines 1 and 2 in one block, and line 3 in the other.

If it is necessary to use the `#distractor` suffix, add it after the last line of the block.

### Multiple choice toggle

For toggles, the syntax is `$$toggle::correct choice::other incorrect choices::...$$`; the first choice MUST be the correct answer. The choices are shuffled for users on display. See [here](https://github.com/creativecomputingcookbook/cwp-11ty/blob/77d6835f9c1ccaedae531b40da6d801edb880961/src/parsons-test.md?plain=1#L207) for an example.

### Comments

Code comments are removed from code blocks and placed in tooltips when dragging blocks.

## Constructing a Parsons problem

(This part is non-technical, probably outdated, and has not been reviewed again.)

### Basics

#### Sections of Code

General introduction of setup & loop function blocks. I suppose it's possible to have a cartesian product of different blocks of code and different function blocks (say we have `void setup() { ... }` or `void loop() { ... }` and 3 functions, then we'd have 6 blocks to arrange), but there should be discussions on whether parsons is really necessary.

### Binary Conditionals

```c
const int TILT_PIN = 4;

void loop() {
    tiltState = digitalRead(TILT_PIN);

    if (tiltState == HIGH) {
        Serial.println("Tilt HIGH"); 
    } else {
        Serial.println("Tilt LOW"); 
    }
}
```

#### Multiple Thresholds

Something similar to above. The if-else should be inequalities.

#### Counters

For loop incrementing. We can add conditionals.

```c
const int TILT_PIN = 4;
var int low = 0, high = 0;

void loop() {
    tiltState = digitalRead(TILT_PIN);

    if (tiltState == HIGH) {
        high++;
    } else {
        low++;
    }
    Serial.println("High: " + high + ", low: " + low);
}
```

### Combinations

In general we should not give away the answer via variable names.

Assume the following blocks exist in all cases:

```c
const int INPUT_PIN = 9;
const int OUTPUT_PIN = 10;
int input_val = 0
```
```c
void setup() {
  Serial.begin(9600);
  pinMode(INPUT_PIN, INPUT)
```
```c
}

void loop() {
```
```c
} // after loop()
```

#### Potentiometer

Note that this is analog. In variables:

```c
const int INPUT_PIN = A0;
```

In loop:

```c
  input_val = analogRead(POT_PIN);
```

#### Tilt Sensor

In loop:

```c
  input_val = digitalRead(INPUT_PIN);
```

#### Ultrasonic Sensor

The trigger will just be called trigger, there's no other way around.

In variables:
```c
const int TRIG_PIN = 11;
```

In setup:
```c
  pinMode(TRIG_PIN, OUTPUT);
```

#### Angular servo

In variables:

```c
#include <Servo.h>
Servo myServo;
```

In loop, for 2-state inputs:

```c
  if (input_val == HIGH) {
    myServo.write(180);
  }
  else {
    myServo.write(0);
  }
```

TODO: in loop, for continuous inputs

#### LED strip

```c
#include <Adafruit_NeoPixel.h>
```
```c
int brightness = 50;
```
