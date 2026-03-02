# YAGSL Strict Configuration Schemas

This repository provides strict JSON Schemas for all YAGSL configuration files, including module definitions, physical properties, PIDF settings, controller properties, and the top‑level swerve drive configuration. These schemas enforce structure, units, valid device types, and mechanical conventions so teams can validate their configs automatically and avoid common mistakes.

The schemas are designed to work with the YAGSL config generator and the standard `/deploy/swerve/` directory layout used by FRC teams.

## Why this exists

YAGSL’s configuration format is powerful but easy to misconfigure. Teams often struggle with:

*   inconsistent units
*   incorrect module locations
*   wrong encoder offsets
*   mismatched inversion settings
*   invalid motor or IMU types
*   silent typos in JSON files
    

This repository solves those problems by providing:

*   strict JSON Schemas (`additionalProperties: false`)
*   unit‑aware descriptions
*   enumerated motor and IMU types
*   clear CCW‑positive rotation rules
*   mechanical zero reference documentation
*   test examples that validate against the schemas
    

These schemas can be used in editors (VSCode, IntelliJ), CI pipelines, or standalone validators.

## Directory structure

```
/
├── schemas/
│   ├── module.schema.json
│   ├── physicalproperties.schema.json
│   ├── pidfproperties.schema.json
│   ├── controllerproperties.schema.json
│   └── swervedrive.schema.json
│
└── tests/
    ├── modules/
    │   ├── backleft.json
    │   ├── frontright.json
    │   └── ...
    ├── physicalproperties.json
    ├── pidfproperties.json
    ├── controllerproperties.json
    └── swervedrive.json
```

Each test file includes a `$schema` field pointing to the corresponding schema using a relative path such as:

```json
"$schema": "../schemas/module.schema.json"
```

This allows editors and validators to resolve the schema without absolute paths.

## Mechanical conventions enforced by the schemas

### Coordinate frame

All module locations use the standard FRC/YAGSL coordinate frame:

*   **+X = forward**
*   **+Y = left**
*   **+CCW = positive rotation**
    

Module `location.front` corresponds to +X (inches forward from robot center). Module `location.left` corresponds to +Y (inches left from robot center).

### Module mechanical zero

The `absoluteEncoderOffset` field includes a strict definition of the mechanical zero position:

> The offset must be measured when the wheel is pointed exactly forward (+X direction) and the bevel gear is parallel to the X‑axis with the bevel facing left.

This matches the standard swerve module reference orientation used by YAGSL and the diagram in the documentation.

### CCW‑positive rotation rules

The schemas document the required sign conventions:

*   **Angle motors** must increase angle when rotating CCW.
*   **Drive encoders** must increase when the wheel drives forward (+X).
*   **Absolute encoders** must increase CCW from the mechanical zero.
*   **IMU yaw** must increase CCW (standard FRC convention).
    

These rules are included in the descriptions for `inverted.angle`, `inverted.drive`, `absoluteEncoderInverted`, and `invertedIMU`.

## Device type validation

The schemas strictly validate motor and IMU types using enumerations.

### Supported motor types

Includes SparkMAX, SparkFlex, Thrifty Nova, Falcon, Kraken, TalonFXS, and CIM variants.

### Supported IMU types

Includes Pigeon, Pigeon2, NavX (all interfaces), AnalogGyro, ADIS16448, ADIS16470, and ADXRS450.

If a team enters an unsupported type, validation fails immediately.

## Units enforced by the schemas

*   **Module locations:** inches
*   **Absolute encoder offset:** degrees
*   **Robot mass:** pounds
*   **Wheel diameter:** inches
*   **Gear ratios:** expressed as x:1 (decimal)
*   **Ramp rates:** seconds
*   **PIDF gains:** unitless
    

Each field includes a description specifying its unit.

## Diagram

You can reference the following diagram provided by YAGSL:

![Robot/Module CCW Diagram](YAGSL_Diagram.png)

## Validating configuration files

Any JSON Schema validator can be used. For example, with Node.js and AJV:

```bash
npm install ajv ajv-formats
```


```js
const Ajv = require("ajv");
```

This can be added to CI to prevent invalid configs from being committed.

## Limitations

JSON Schema cannot enforce **global CAN ID uniqueness across multiple files**. A small script or CI check can handle that separately.

## Contributing

Pull requests are welcome for:

*   additional device types
*   improved descriptions
*   expanded test cases
*   CI validation workflows
*   schema refinements
    

All schemas are strict by design; changes should preserve that property unless explicitly discussed.