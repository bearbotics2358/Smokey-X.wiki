### Last Update: 1/29/18
### Author: Nate Coirier

## public methods:
* `	Collector(int TalonPort1, int TalonPort2);`
* 	`virtual ~Collector() = default;`
* 	`void Update(float val, uint8_t syncGroup = 0);`
## private methods + data:
* `	CANTalon a_CollectorOne;`
* 	`CANTalon a_CollectorTwo;`