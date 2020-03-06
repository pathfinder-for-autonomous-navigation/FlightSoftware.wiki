We want to standardize naming conventions of the many different objects that'll be floating around. Here's what I've been using so far and what I want to propose we use from this point onward:

- The `_sr` suffix indicates an object is a serializer
- The `_f` suffix indicates that an object is a StateField
- The `_fp` suffix indicates that an object is a shared_ptr to a StateField

Some class naming conventions: the three kinds of ControlTasks we should have are Managers, Monitors, and Controls. Monitors just passively read data (either from sensors or from other State Fields) and dump the results of calculations into other state fields. Controls read state fields and cause changes to other state fields or actuators. Managers might have a more overarching purpose of both monitoring and controlling.

These distinctions aren't super tidy, but are meant to be guidelines for naming.

Within a state machine: use `dispatch_<state name>` as the naming convention for running an event sequence associated with a particular state of the machine.

A state field representing a state field state should use the unsigned int type in order to allow the state to be serialized and read/written from/to ground, but within the class should use an enum for tracking the value. See `mission_mode_f` in MissionManager as an example.

Enums should be branched off into their own separate files, with file ending `.enum`, so that they can be easily read by Python scripts for processing. At the top of the enum should be a comment indicating for which state field the enum encodes data. See `mission_state_t.enum` as an example.

Enums should be enum classes, so that the compiler can enforce some type-checking for values and so that their scope is cleaner.

If we need to create multiple state fields of a similar kind, use the `std::vector` class and use the `_fm` suffix to denote "multiple fields". Example:

`std::vector<WritableStateField<float>> sun_sensor_voltages_fm;`

Fault state fields should be marked with the suffix `_fault_f` rather than simply `_f`.