# 1\. Showcase of the Layered Architecture used in Robot4e

Important stuff to have in the framework:

- Dependency Injection
  - What is Dependency Injection: <https://youtu.be/IKD2-MAkXyQ?si=ft5JGdymDMqFuvdd>
  - A great short explanation of how it's done in Modern C++: <https://youtu.be/Yr0w62Gjrlw?si=v8y3Rn8-tTaTjRTJ>
  - By controlling the lifetime of the dependencies, it would modularize the including of the library components which would be beneficial to reduce the size of the project binary compiled <https://youtu.be/yunF2PgJlHU?si=hTFueoEhBdWbuFoW>
  - Good for testing, because if we want to check if it works with one, the other or both dependencies at the same time


- HAL(Hardware Abstraction Layer)
  - IMotor
  - IPwm
- PAL(PlatformAbstraction Layer)
  - ServoMotor
  - StepperMotor
  - PwmChannel
  - Ble (Advertising, Ble Controller, Device...)
- Board
  - It’s preferable to place the board on the application layer, as it aligns more closely with the application's structure rather than directly with the embedded framework
- OSAL(Operating System Abstraction Layer)
  - Unit Testing(Will usually use FreeRTOS, but if we want to use Windows/Linux)

## 1.1 Principles of the Architecture

The following principles and rules are among those used in defining the architecture:

a. Hierarchical approach

b. Lower layers provide services and implement interfaces

c. Upper layers implement mission algorithms and maintain mission state

d. Commands flow down

e. Data flow up and down

f. No direct software dependencies “up’ the architecture; down only.

- The lower layers should have no dependencies on higher layers. This is key to the reuse of the architecture.

Paper on how this architecture is used in Embedded Development with Ada 83 for Standard-Missile Control <https://www.embedur.ai/embedded-system-ecosystem/>

## 1.2 Specifications of the Architecture

Benefits:

- Easily extendable
- Reusable

Tradeoffs:

- Business logic could be modified
- No dynamic allocation

# 2\. ETL(Embedded Template Library)

ETL or the Embedded Template Library is a stepping stone, we will see the examples for how to implement stuff from here:

<https://www.etlcpp.com/home.html>

# 3\. Showcase of RustBoard project

GitHub repo: <https://github.com/65787978/esp32_rustboard>

Goran explained how he developed his DIY keyboard firmware using Rust. He had to start multiple times due to the lack of proper thought-out architecture.

He said that seeing:

```
&Arc<spinMutex<FnvIndexMap<(i8, i8), (Instant, bool), PRESSED_KEYS_INDEXMAP_SIZE>>>
```

would scare lots of new people, but after using it proactively one can get a grasp of it very quickly.

We discussed the usage of pointers in Rust:

- &lt;Arc&gt; is a pointer, said Angel, and we discussed how that is happening in the background

# 4\. Decision on technology (Rust vs. C++)

Vasilaki argued that C++ would scare new people less than Rust, but Rust will excite more people than C++ at the same time. Both choices would lose people.

Vasilaki asked if it's a good idea to have both, a C++ and a Rust Embedded Framework and simultaneously implement the same functionalities in both.

Angel said that it is not viable to maintain both at the same time, because of how different the C++ and Rust are. Rust has compiler limitations and not all C++ code will be compilable in Rust, thus not able to have a 1:1 translation of the framework which introduces complications.

Kristina said that she has knowledge of how C++ framework works, and that she wants to see and learn something new. Angel added that Rust-Embedded is something new, and it is a good thing that we are on the forefront of it. Probably the first Rust Embedded Framework in Macedonia.

All the present people didn't have anything against Rust, so...

> ### **It was <span style="color: rgb(238, 240, 255)">unanimously decided to use Rust for the shared Embedded Framework.</span>**

# 5\. Actionables

**Vasilaki will create the repo on Base42's GitHub. But firstly, a name should be found for the project.**