We use [js-parsons](https://js-parsons.github.io/). There is no documentation, but examples on that website could also be helpful.

The current implementation is that each line is a block. Also "distractors" are permitted.

There are no multi-line blocks yet, but it should be technically possible and you do not need worry about the implementation if it is necessary.

There are no immovable blocks and I am not confident about implementation, but I could try.

The default setting in the pages requires users to also drag the code to the correct indentation. This can be debated.

## Basics

### Sections of Code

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

### Multiple Thresholds

Something similar to above. The if-else should be inequalities.

### Counters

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

### Input to output

Create a sample input with two different values and a sample output with two different values. The values should NOT match each other.

I struggle to understand the difference between "Combining Code for Input and Output" and "Mapping a Spectrum of One thing to another". I suppose one involves discrete values and the other one continuous?

## Tilt Sensor

Here we can consider blocks of code.

TODO...