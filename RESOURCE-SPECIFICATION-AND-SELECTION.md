### MOTOR SIZING OF JHONSON DC GEAR MOTOR

Mass[m]=1.5kg

radius[r]=7cm

Force = m = 1.5 kgcm
erwer
Torque = F*r=1.5kgcm * 7 = 10.5 kgcm

Total torque = torque * factor of safety = 10.5*1.5 = 15.75 kgcm

Motor selected = 60 RPM high torque side shaft Jhonson DC gear motor 

## POWER ADAPTOR CALCULATION 
I=Stall current*number of motors* F.O.S
I=2600 * 1.2 = 3120 mA = 3.12A
as per our calculation we are going to use power adapter of 12v-3.12A
|
|Name | Specification |current specific|  Quantity|  weight(gm)|
|-----|------|-----|------|-----|
|Power adapter |12v|  2A|  1 |100gm|
|--|----|----|----|----|-----|                                                                                                          
|microcontroller | mega 2560 Arduino mega | 50mA| 1| 36gm|
|--|-----|-----|-----|-----|----|                                                                                                                    
|DC motor | Johnson DC motor with high torque|  900mA | 1 | 150gm|
|--|-----|-----|-----|-----|-----|
|Sensor | IR sensor has sensing distance 2-10cm which is a rectangular body type |20mA|  1 |15gm|
|--|-----|-----|-----|-----|-----|                                                                                                            
|Bluetooth module  |this module is used to receive data and send it to Arduino through Tx pin of Bluetooth module |12mA|1 |50gm|
|--|--------|---------|-----|-----|------|                                                                                                        |servo motor  |Tower pro SG90| 650mA|2 |72gm|
|--|------|------|-----|-----|-----|
|Stepper motor| NEMMA stepper motor with extremely High efficiency and full load speed |400mA|1| 400gm|
|--|-------|------|------|-------|-------|




