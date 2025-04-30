smallest es6 engine
The smallest ES6-supporting JavaScript engines are primarily designed for resource-constrained environments like microcontrollers. Here's a look at some of the top contenders: 
1. Microvium:
Size: Reportedly under 16 kB of flash memory (ROM) and 64 bytes of RAM per VM while idle.
ES6 Support: Supports a useful subset of the JavaScript language, including ES6 features like classes.
Unique Feature: Employs a "snapshotting" approach where part of the JavaScript code is run at build time, leading to advantages in size and performance. 
2. Elk:
Size: Has a small footprint, using about 20KB of flash/disk and around 100 bytes of RAM for its core VM.
ES6 Support: Implements a small but practical subset of ES6.
Target: Designed for microcontroller development and embedded systems, offering flexibility in customizing firmware via JavaScript. 
3. JerryScript:
Size: Designed for devices with less than 64 KB of RAM and less than 200 KB of flash memory.
ES6 Support: Full ECMAScript 5.1 compliance and a growing subset of ES6 (70% compliance with ECMAScript 2025 standard according to the Kangax Compatibilty Table).
Focus: A lightweight engine for the Internet of Things (IoT), prioritizing low memory consumption. 
4. mJS:
Size: On a 32-bit ARM, it uses approximately 50k of flash memory and less than 1k of RAM.
ES6 Support: Implements a strict subset of ES6.
Context: Part of MongooseOS, aiming for small footprint and easy C/C++ interoperability. 
5. Duktape:
Size: Embeddable and compact, suitable for platforms with 160kB flash and 64kB RAM.
ES6 Support: Primarily ECMAScript E5/E5.1 compliant, with some semantics updated from ES2015+ and partial support for ES2015 (E6) and ES2016 (E7).
Key Features: Known for its portability, compact footprint, and embeddability into C/C++ projects. 
Note: ES6 support levels can vary, so reviewing each engine's specific documentation is recommended if you need particular ES6 features. 