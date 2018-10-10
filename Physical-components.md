# Physical Components

Here is a list of the physical components that compose the datacenter

* Orange Pi One Plus x7
* Network Switch
* USB Power supply

## Compute Power

Orange Pi One Plus has been choose because those characteristics were important.

* 64bits architecture
* 1Gb RAM
* Ethernet
* Price (20$)

The latest One Plus are using the ARM H6 CPUs. The latter are not yet the best supported by the community but

* The remaining bug / incompatibilities are minor
* Our use case is focused on mainstream problems & abstraction

In other words, what we need at the CPU / OS level is not limited by the problems H6 / Linux may have. Since we don't want to connect any external device but run higher levels of abstractions, the choice seems OK at first.

## Power Supply

Small cards like the One Plus or Raspberrys' are often power with a 5V USB power. For simplicity, a USB power hub has been choose over 7 sector adapters.