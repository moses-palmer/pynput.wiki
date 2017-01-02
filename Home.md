# Planned features

*  **Support for simulating multi touch tablets.** This would be a new type of input device along *keyboard* and *mouse*. I have not yet looked in to whether this is actually supported on all platforms.
*  **Migration plan for Linux.** Since *X* will soon be replaced in some distributions, backends to support *Wayland* and *Mir* are required. This may unfortunately not be possible, since at least *Wayland* does not support any of the functionality required by *pynput* by default.
*  **Support for all [lock keys](https://en.wikipedia.org/wiki/Language_input_keys).** The first step would be make the *caps lock* implementation less hardcoded to make is easier to add lock keys. This first step would also help with implementing support for the numeric keypad and *num lock*.
*  **Adding a `CONTRIBUTING.md` file.**
