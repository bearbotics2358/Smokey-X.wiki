### Last Update: 1/29/18
### Author: Nate Coirier

## public methods:
* `	GearFlicker(int TalonPort);`
* 	`virtual ~GearFlicker() = default;`
* 	`void Set(float val);`
* 	`void Update();`
## private methods + data:
*       `CANTalon a_GearFlicker;`
* 	`float setVal;`
* 	`float tLastSet;`